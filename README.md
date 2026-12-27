# blood-mail

Send email from [Blood](https://github.com/anomalyco/blood). Write a message once, then send it through your own SMTP server or any of 11 providers.

> Blood is pre-alpha and its TLS code has not been audited. Try this library out, but do not depend on it for mail that matters yet.

```blood
let body = mail.html.page([
    mail.html.heading("Welcome, $name"),
    mail.html.text("Your account is ready."),
    mail.html.button("Confirm address", url),
], preview: "Confirm your address")?

let message = mail.Message.new("Acme <hi@acme.com>", "ana@example.com", "Welcome").with_body(body)
let receipt = mail.Mailer.send(message)?
```

Code that sends only `needs { mail.Mailer }`. What does the sending is chosen once, in `main`:

```blood
provide { mail.smtp.Smtp(mail.smtp.server("smtp.example.com").with_login(user, password)) } { app()? }

provide { http.DnsLookup, http.ClientFetch(http.ClientFetchConfig.default()), mail.api.Api(mail.api.resend(key)) } { app()? }
```

[examples/main.blood](examples/main.blood) is a whole program.

## Install

For HTML and the in-memory mailer:

```sh
blood pkg add github:simciudev/blood-mail --tag=v0.1.0 --path=mail --caps=.Clock
blood pkg add github:simciudev/blood-mail --tag=v0.1.0 --path=mail/html --name=mail.html --caps=.Clock
```

Sending needs the network, and Blood wants that approved by hand. This `package.blood` has everything:

```blood
Package {
    name: "app"
    entry: "app.main"
    caps: [.Clock, .Env, .Fs, .Net, .Process, .Random, .Scheduler, .Stdio]
    deps: [
        Dep {
            name: "mail"
            source: .Git { url: "https://github.com/simciudev/blood-mail.git", tag: "v0.1.0", path: "mail" }
            caps: [.Clock]
        }
        Dep {
            name: "mail.html"
            source: .Git { url: "https://github.com/simciudev/blood-mail.git", tag: "v0.1.0", path: "mail/html" }
            caps: [.Clock]
        }
        Dep {
            name: "mail.smtp"
            source: .Git { url: "https://github.com/simciudev/blood-mail.git", tag: "v0.1.0", path: "mail/smtp" }
            caps: [.Clock, .Fs, .Net, .Random]
        }
        Dep {
            name: "mail.api"
            source: .Git { url: "https://github.com/simciudev/blood-mail.git", tag: "v0.1.0", path: "mail/api" }
            caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler]
        }
        Dep { name: "http", source: .Blood, caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler] }
    ]
    grants: [
        Grant { via: ["mail.smtp", "tls"], caps: [.Fs] }
        Grant { via: ["mail.smtp", "tls.io"], caps: [.Fs, .Net] }
        Grant { via: ["http", "schedule"], caps: [.Clock] }
    ]
}
```

Then run `blood pkg lock`.

## Packages

| Package | What it has |
|---|---|
| `mail` | `Message`, `Mailer`, checks, MIME, `Memory`, `Retry`, `Redirect` |
| `mail.html` | HTML blocks and templates |
| `mail.api` | Providers over HTTPS |
| `mail.smtp` | SMTP |

## HTML

`mail.html.page` turns blocks into HTML with a dark mode, and a plain text version. The blocks are `heading`, `text`, `note`, `button`, `link`, `image`, `list`, `code` (for one-time codes), `divider`, `raw` (your own HTML) and `embed` (a filled template). Colors, font and width are in `Theme`.

For your own HTML with fields, use a template:

```blood
let t = mail.html.Template.parse("<h1>Invoice {{number}}</h1>")?
let body = t.fill([("number", "42")])?
```

`{{name}}` is escaped. `{{{name}}}` goes in as it is, so never give it text from a user.

## Providers

| `mail.api.` | Reply-to | Headers | Tags | `send_at` | Inline images |
|---|---|---|---|---|---|
| `brevo` | 1 | yes | any | yes | no |
| `mailersend` | 1 | yes | 5 | yes | yes |
| `mailjet` | 1 | yes | 1 | no | yes |
| `mailpace` | 1 | no | any | no | yes |
| `mailtrap` | 1 | yes | 1 | no | yes |
| `postmark` | any | yes | 1 | no | yes |
| `resend` | any | yes | any | yes | yes |
| `sendgrid` | 1 | yes | 10 | yes | yes |
| `ses` | any | yes | 50 | no | yes |
| `smtp2go` | 1 | yes | 0 | yes | yes |
| `zeptomail` | any | yes | 0 | no | yes |

A message that uses something its provider lacks fails with `Invalid`. Nothing is dropped silently. `idempotency_key` only has an effect at Resend.

Regions and sandboxes: `.with_base_url(..)`. ZeptoMail's newer docs name another address, `https://cpaas.zoho.com`; set it this way if your account uses it.

## SMTP

- `server(host)` uses TLS on port 465. `.with_starttls()` uses port 587, and stops if the server does not offer TLS.
- `.with_plain(port)` has no TLS. A password is then only sent to this machine.
- `.with_ca_pem(pem)` trusts a private certificate authority.
- `.check_login()` tests the settings without sending.
- Each message uses its own connection. If one recipient is refused, nobody gets the message.

**Blood only speaks TLS 1.3.** Servers limited to TLS 1.2 fail. On 27 December 2026 that included Mailgun (API and SMTP) and Postmark's SMTP server. Postmark's API works.

## Errors

Add `mail.Mailer.Retry(mail.RetryPolicy {})`, `mail.api.Backup(provider)` or `mail.smtp.Backup(config)` after a mailer in the same `provide` to handle a failed send:

| Error | Was it sent? | `Retry` | `Backup` |
|---|---|---|---|
| `Invalid` | no, the message is wrong | stops | stops |
| `Rejected` | no | stops | sends |
| `Unavailable` | no | tries again | sends |
| `Unknown` | maybe | stops | stops |

`Unknown` means the connection broke after the message went out. The library never sends again by itself then, because the person could get it twice.

## Tests

`mail.Mailer.Memory` keeps messages instead of sending them, and `mail.Outbox.sent()` returns them. `mail.Mailer.Redirect(inbox)` sends everything to one address, for staging.

## For coding agents

[skills/blood-mail/SKILL.md](skills/blood-mail/SKILL.md) teaches an agent to install, use and test this library. Copy the `skills/blood-mail` folder to where your agent keeps skills, such as `.claude/skills/` in your project.

## License

[MIT](LICENSE)
