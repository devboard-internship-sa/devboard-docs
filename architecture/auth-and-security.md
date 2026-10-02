# Auth & security

Two separate layers of trust, with different mechanisms:

1. **Who the user is** — JWTs issued by auth.
2. **Which service may call which** — one shared internal key.

## Layer 1 — user identity (JWT)

**auth** is the only place a password is checked. Login goes browser → issue-tracker → auth, and auth returns two HS256 JWTs signed with `JWT_SECRET_KEY`:

| Token | Lifetime | Carries | Tracked in DB? |
|---|---|---|---|
| **Access** | 15 min (default) | `sub` (user id), `email`, `global_role`, `type=access` | No — can't be revoked early |
| **Refresh** | 7 days (default) | `sub`, `jti`, `type=refresh` | Yes — one row per token, revocable |

**Refresh tokens rotate.** Every `POST /refresh`:

- revokes the refresh token that was just used,
- returns a **new access token and a new refresh token**.

The client must store the new refresh token. Reusing an old one gets a 401.

Revocation paths (all work on refresh-token rows):

- logout → revoke one
- logout all / password change / password reset / account deletion → revoke all for the user

### Who checks the JWT

- **issue-tracker** checks it on every request, **locally**. It decodes with the same `JWT_SECRET_KEY`, requires `type=access`, then loads the local `User` mirror. No call to auth.
- **auth** checks it too, but only on the few endpoints that act *as* a user: `/create`, `/delete/{id}`, `/password/change`. issue-tracker forwards the browser's `Authorization` header on those calls.
- **files, integrations, email, analytics never see a JWT.** They trust the ids issue-tracker sends them.
- **chat is the exception.** issue-tracker forwards the browser's `Authorization: Bearer` header plus an `X-User-Id` header so chat's MCP tools can call issue-tracker on the user's behalf, using their own access rights.

## Layer 2 — service-to-service trust (shared internal key)

Every backend-to-backend call carries:

```
X-Internal-Service-Key: <shared secret>
```

- Each service compares it to its own `INTERNAL_SERVICE_SECRET` in constant time. auth hashes both sides with SHA-256 first, so the comparison doesn't leak length.
- Mismatch → 401.
- It's **one secret for all services** — not per service, not a token exchange. Whoever holds it can call any internal endpoint anywhere.

It gates: issue-tracker → auth / files / integrations / analytics / email / chat, auth → email, and all integrations and analytics management endpoints.

Two deliberate exceptions:

- **Git webhooks** (`POST /api/webhooks/github/`, `/gitlab/` on integrations) — GitHub/GitLab don't have the key. They're verified per project instead: HMAC-SHA256 signature (GitHub) or a static token header (GitLab). See the [webhook flow](flows/webhook-notification-flow.md).
- **File bytes** (browser ↔ MinIO) — authorized by a short-lived presigned URL. See the [file upload flow](flows/file-upload-flow.md).

## Where authorization happens

All of it lives in **issue-tracker**, before it calls anything else.

- **Team roles:** owner / admin / member → `HasTeamPermission`.
- **Project roles:** owner / project_admin / contributor / viewer → `HasProjectPermission`. A project role can be inherited from the team role.
- **Attachments:** a separate entity-based check (`assert_entity_access`). On confirm it also checks that **the confirming user is the uploader** — otherwise the file is deleted.
- **Reports / activity feeds:** `CanViewProject`, then proxied to analytics.
- **Chat:** `CanViewProject`, then proxied to chat with the user's JWT and user id forwarded.
- **Notifications:** proxied per user id.

The downstream services just trust the ids they receive (`uploader_id`, `user_id`, `project_id`...). Fine while issue-tracker is the only public entry point. Not fine if any other service is ever exposed directly.

## Superadmin

- auth stores `global_role` (`standard` / `super_admin`) and puts it in the access token.
- issue-tracker reads it off the token per request (not stored locally) and **bypasses team/project role checks** for super admins.
- Only a super admin can list all users and create users directly (`POST /api/users/`, which calls auth `/create` — auth re-checks the role from the forwarded JWT).
- Bootstrapping the first one: the `create_superadmin` CLI script in the auth repo writes straight to the database, skipping the API and email validation.
