# Auth & security

There are two separate layers of trust in DevBoard: **who the user is**, and **which service is allowed to call which**. They use completely different mechanisms.

## Layer 1 — user identity (JWT)

The **auth** service is the only place a password is ever checked. When a user logs in (via `issue-tracker`, which proxies the call), auth returns two JWTs, both signed with the same shared secret (HS256):

- **Access token** — short-lived (15 minutes by default). Carries the user id, email, and role (`standard` or `super_admin`). This is the token sent as `Authorization: Bearer <token>` on every normal API call.
- **Refresh token** — longer-lived (7 days by default). Used only to get a new access token from `/api/auth/refresh`. Each refresh token is also tracked as a row in auth's database, so it can be individually revoked (logout) or bulk-revoked (logout of all sessions, password change, account deletion).

Access tokens are **not** tracked in a database — there's no way to revoke one before it expires. That's an accepted trade-off for keeping their lifetime short.

The important part: **issue-tracker validates these tokens itself**, using the same shared `JWT_SECRET_KEY` that auth signs them with. It does not call the auth service to ask "is this token valid?" on every request — it just decodes and checks the signature locally. This keeps the hot path fast, at the cost of issue-tracker and auth needing to agree on the same secret out-of-band.

None of the other services (files, integrations, email, analytics) look at the user's JWT at all. They trust whatever user id issue-tracker tells them.

## Layer 2 — service-to-service trust (shared internal key)

Every backend-to-backend call carries a header:

```
X-Internal-Service-Key: <shared secret>
```

Each service checks this header against its own `INTERNAL_SERVICE_SECRET` environment variable using a constant-time comparison, and rejects the call with 401 if it doesn't match. This is a single shared secret, not a per-service credential or a token exchange — any service (or anyone) holding that value can call any internal endpoint on any other service, including sensitive ones like "create user" or "delete user" on auth.

This header gates essentially everything: issue-tracker → auth, issue-tracker → files, issue-tracker → integrations, auth → email, and all of integrations' and analytics' own management endpoints.

There are two deliberate exceptions:

- **Inbound Git webhooks** (`POST /api/webhooks/github`, `/gitlab` on integrations) skip the internal key entirely, because GitHub/GitLab obviously don't have it. Instead they're verified with the provider's own signature scheme — see [the webhook flow](flows/webhook-notification-flow.md) for details.
- **Direct-to-storage upload/download** (browser ↔ MinIO) doesn't go through any DevBoard service at all for the actual bytes — it's authorized by a short-lived presigned URL instead. See [the file upload flow](flows/file-upload-flow.md).

## What this means in practice

Because files, integrations, email, and analytics never check a user's JWT, they have no independent way to know *whether the caller was actually allowed to act as that user*.

All of that authorization is enforced once, in issue-tracker, before it ever calls another service — team/project membership, and roles (owner/admin/member at the team level; owner/project_admin/contributor/viewer at the project level). The other services simply trust the ids issue-tracker passes them (`uploader_id`, `actor_id`, `user_id`, etc.).

That's a reasonable design for a system where issue-tracker is the only public entry point. But it does mean: if another service's internal-key-gated endpoint were ever exposed directly to the internet, there would be nothing stopping a caller from acting as any user, simply by supplying whatever id it wants.

## Superadmin

Auth has a `global_role` on the user (`standard` / `super_admin`), set at creation time and carried as a claim in the access token. issue-tracker reads that claim off the token at request time — it isn't stored again locally — and uses it to bypass ordinary team/project role checks. A super admin can act on any team or project.

There's also a one-off CLI script in the auth repo (`create_superadmin`) for bootstrapping the very first super admin account directly in the database, bypassing the API and email validation entirely.
