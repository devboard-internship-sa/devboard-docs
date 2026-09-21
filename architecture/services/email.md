# email

## What it is

A stateless mailer. It has no database and no logic of its own beyond "render a template and send it over SMTP." It exists so that no other service needs to know how to talk SMTP or manage email templates.

- **Stack:** FastAPI, `aiosmtplib`, Jinja2. Port 8004.
- **Data store:** none. Every request is handled and forgotten.
- **How it fits in:** called synchronously over HTTP by other services (today, only auth) when a transactional email needs to go out. It doesn't listen to the Redis event stream and doesn't call anything else itself.

## Responsibilities

Exactly three kinds of email, one template each:

| Endpoint | Template | Sent when |
|---|---|---|
| `POST /api/email/password/reset` | `password_reset.html` | A user requests a password reset |
| `POST /api/email/validate` | `email_validation.html` | A user registers, or asks to resend validation |
| `POST /api/email/member-assign` | `member_added.html` | Someone is added to a project or team |

There's also a plain `GET /health` that opens a raw socket to the SMTP host to confirm it's reachable.

## How sending actually works

The HTTP response returns immediately — the send itself runs as a FastAPI background task on the same request, not on a separate worker or queue. That means:

- If SMTP is down or the send fails, the caller already got a 200 and never finds out.
- There's no retry logic anywhere in this service.

## Auth

Every `/api/email/*` route requires the shared internal service key (`X-Internal-Service-Key`) — there's no JWT check and no call back to auth. Whoever holds the shared secret can trigger any of these emails to any address.

## Notable gaps

- No retries or delivery confirmation — a failed send is only visible in the service's own logs.
- The email-validation template reuses a variable named `reset_url` for the validation link (copy-paste leftover, harmless but worth knowing if you're editing templates).
