# Auth

## What it is

The identity service. The only place passwords are stored or checked, and the only issuer of JWTs.

- **Stack:** FastAPI, async SQLAlchemy, PostgreSQL, Alembic. Port 8003.
- **Data store:** own Postgres — `User` + one table each for refresh, email-validation and password-reset tokens.
- **How it fits in:**
  - Called only by issue-tracker (which proxies every `/api/auth/*` route).
  - Calls the email service for validation and reset mails.

## Responsibilities

- Register, login, refresh (with rotation), logout (one session / all sessions).
- Password change, password reset request + confirm.
- Email validation confirm + resend.
- Superadmin-only user creation.
- Soft-delete of accounts.
- Internal rollback endpoint for the register saga (undo a user if issue-tracker fails to create its mirror row).

## Main endpoints

All under `/api/auth`, all require the internal service key (see [auth & security](../auth-and-security.md)). Rows marked **JWT** also need the user's access token, forwarded by issue-tracker.

| Endpoint | Purpose |
|---|---|
| `POST /register` | Create user (unvalidated) + send validation mail |
| `POST /login` | Issue access + refresh tokens + user info |
| `POST /refresh` | Revoke the used refresh token, issue a new access **and** refresh token |
| `POST /logout`, `/logout/all` | Revoke one / all refresh tokens |
| `POST /create` — **JWT** | Superadmin creates a user (already validated) |
| `DELETE /delete/{user_id}` — **JWT** | Soft-delete self, or anyone if superadmin |
| `POST /password/change` — **JWT** | Change password, revoke all sessions |
| `POST /password/reset`, `/password/reset-confirm` | Reset flow (15-min token) |
| `POST /email/validate`, `/email/resend-validation` | Validation flow (1-day token). Validate returns the `user_id` so issue-tracker can mark its mirror row validated |
| `DELETE /internal/rollback/{user_id}` | Register-saga cleanup |

No `/me` or "is this token valid?" endpoint — issue-tracker decodes tokens itself.

## Login rules

- Wrong email/password, or deleted account → **401**.
- Correct password but inactive or not yet email-validated → **403**.

## Talking to email

- Validation and reset mails go through one helper with a 5 s timeout.
- **If the email service fails, the request fails** (400 "Failed to send verification/reset email").
  - Password reset: the new reset token is revoked before returning the error.
  - Resend validation: same error bubbles up.
- The email service answers before actually sending (background task), so an **SMTP** failure is still invisible here.

## Soft delete

Deleting a user keeps the row but:

- clears `email` (so it can be re-registered),
- sets `is_active = false` and `deleted_at`,
- revokes every refresh token.

All read paths check `deleted_at`.

## Notable gaps

- No rate limiting on login, reset, or resend.
- Expired/revoked token rows are never cleaned up.
- **Register + email failure leaves a user behind.** The user and validation token are committed *before* the mail is sent, so the later rollback doesn't undo them. The caller gets a 400, but the email is now "taken" — the user has to use resend-validation.
- Refresh rotation has no reuse detection: replaying an old refresh token is rejected, but doesn't revoke the rest of that user's sessions.
