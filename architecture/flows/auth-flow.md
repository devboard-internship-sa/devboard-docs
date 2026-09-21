# Flow: register, login, refresh

All of these are initiated by the browser calling **issue-tracker**, which proxies straight through to **auth**.

issue-tracker also keeps its own local copy of the user record. That's how both services end up agreeing on the same user id.

Diagram sources: [auth-flow-register.mmd](../../diagrams/flows/auth-flow-register.mmd), [auth-flow-login-refresh.mmd](../../diagrams/flows/auth-flow-login-refresh.mmd).

## Register

```mermaid
sequenceDiagram
    participant Browser
    participant IT as issue-tracker
    participant Auth as auth
    participant Email as email

    Browser->>IT: POST /api/auth/register/
    IT->>Auth: POST /api/auth/register
    Auth->>Auth: create User row (unvalidated)
    Auth->>Email: POST /api/email/validate
    Email-->>Auth: 200 (fire-and-forget)
    Auth-->>IT: 201, user id
    IT->>IT: create local User row (same id)
    alt local create fails
        IT->>Auth: DELETE /api/auth/internal/rollback/{user_id}
    end
    IT-->>Browser: 201
```

If issue-tracker fails to create its local mirror row after auth already created the account, it calls auth's rollback endpoint to undo the registration.

This is a small saga. It exists so the two services never end up disagreeing about whether a user exists.

## Login

```mermaid
sequenceDiagram
    participant Browser
    participant IT as issue-tracker
    participant Auth as auth

    Browser->>IT: POST /api/auth/login/
    IT->>Auth: POST /api/auth/login
    Auth->>Auth: verify password, issue tokens
    Auth-->>IT: access token, refresh token
    IT-->>Browser: access token, refresh token
```

The browser stores both tokens and sends the access token as `Authorization: Bearer <token>` on every subsequent call. issue-tracker validates that token itself from then on — it doesn't call auth again just to check a request is authenticated.

## Refresh

```mermaid
sequenceDiagram
    participant Browser
    participant IT as issue-tracker
    participant Auth as auth

    Browser->>IT: POST /api/auth/refresh/ (refresh token)
    IT->>Auth: POST /api/auth/refresh
    Auth->>Auth: check JWT signature + DB row not revoked/expired
    Auth-->>IT: new access token
    IT-->>Browser: new access token
```

Once the access token expires (15 minutes by default), the browser uses this to get a new one without asking the user to log in again. See [auth & security](../auth-and-security.md) for how revocation works.
