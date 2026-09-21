# auth

## What it is

The identity service. It's the only place a password is stored or checked, and the only place that issues the JWTs every other user-facing request relies on. Nothing else in the system has its own login logic.

- **Stack:** FastAPI, SQLAlchemy (async), PostgreSQL, Alembic. Port 8003.
- **Data store:** its own Postgres database — `User`, plus one table each for refresh tokens, email-validation tokens, and password-reset tokens.
- **How it fits in:** issue-tracker is the only service that calls it directly for user-facing flows (register/login/refresh/etc.); auth in turn calls the email service to actually send validation and reset emails.

## Responsibilities

- Register, login, logout (single session or all sessions), refresh access tokens.
- Password change and password-reset request/confirm.
- Email validation request/confirm.
- Superadmin user creation and account deletion (soft delete).
- An internal-only rollback endpoint used to clean up a half-created user if a downstream step (like creating the matching row in issue-tracker) fails.

## Main endpoints

All under `/api/auth`, all gated by the internal service key (see [auth & security](../auth-and-security.md)):

| Endpoint | Purpose |
|---|---|
| `POST /register` | Create a user, send an email-validation email |
| `POST /login` | Issue access + refresh tokens |
| `POST /refresh` | Exchange a refresh token for a new access token |
| `POST /logout`, `POST /logout/all` | Revoke one or all refresh tokens |
| `POST /create` | Superadmin-only: create a user directly |
| `DELETE /delete/{user_id}` | Soft-delete a user (self or superadmin), revokes all sessions |
| `POST /password/change`, `/password/reset`, `/password/reset-confirm` | Password flows |
| `POST /email/validate`, `/email/resend-validation` | Email verification flows |
| `DELETE /internal/rollback/{user_id}` | Hard-delete an orphaned user (saga cleanup) |

There's no `/me` or "validate this token" endpoint — other services that need to trust a token decode it themselves with the shared JWT secret rather than asking auth.

## How tokens work

Two tokens come out of a login: a short-lived access token (15 minutes by default) and a longer-lived refresh token (7 days). Only the refresh token is tracked in the database, which is what makes it individually revocable — logout, password change, and account deletion all work by revoking refresh token rows.

Full mechanics — payload contents, algorithm, revocation — are in [auth & security](../auth-and-security.md), since issue-tracker relies on the same tokens.

## Soft delete

Deleting a user doesn't remove the row — it clears the email (freeing it up for re-registration), flips `is_active` off, stamps `deleted_at`, and revokes every session. Every read path checks `deleted_at is None` before treating an account as real.

## Notable gaps

- No rate limiting on login or password-reset attempts.
- Expired/revoked token rows are never cleaned up — they just accumulate.
- The call to email (for validation/reset emails) fails silently if email is unreachable — the user still gets a generic "check your inbox" response either way.
