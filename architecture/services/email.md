# Email

## What it is

A stateless mailer: render a template, send it over SMTP. It exists so no other service has to speak SMTP or own templates.

- **Stack:** FastAPI, `aiosmtplib` (STARTTLS), Jinja2. Port 8004.
- **Data store:** none.
- **How it fits in:** called over HTTP by two services. Doesn't read the Redis stream, doesn't call anyone.

## Endpoints

| Endpoint | Template | Called by | When |
|---|---|---|---|
| `POST /api/email/validate` | `email_validation.html` | auth | Register, resend validation |
| `POST /api/email/password/reset` | `password_reset.html` | auth | Password reset requested |
| `POST /api/email/member-assign` | `member_added.html` | issue-tracker | User added to a team or project |
| `GET /health` | — | — | Opens a socket to the SMTP host. 503 with a generic message if unreachable (details only in logs) |

- Links in mails point at `FRONTEND_URL` (`/email-validate?token=...`, `/reset-password?token=...`).
- All `/api/email/*` routes require the internal service key. No JWT.

## How sending works

- The endpoint returns **200 immediately**; the actual send runs as a FastAPI background task in the same process.
- No queue, no retries inside this service.

What callers see:

- **Service down / unreachable** → caller gets an error.
  - auth turns it into a 400 for the user.
  - issue-tracker retries 3× (1 s, 2 s), then logs and moves on — the member is still added.
- **SMTP fails after the 200** → nobody knows except this service's logs.

## Notable gaps

- No delivery confirmation or retry for SMTP failures.
- Anyone with the internal key can send these mails to any address.
