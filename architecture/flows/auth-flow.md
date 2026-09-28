# Flow: register, login, refresh

- The browser always calls **issue-tracker**, which proxies to **auth**.
- issue-tracker keeps a local `User` mirror with the **same id** as auth's user.

Diagram sources: [auth-flow-register.mmd](../../diagrams/flows/auth-flow-register.mmd), [auth-flow-login-refresh.mmd](../../diagrams/flows/auth-flow-login-refresh.mmd).

## Register + validate email

```mermaid
sequenceDiagram
    participant Browser
    participant IT as issue-tracker
    participant Auth as auth
    participant Email as email

    Browser->>IT: POST /api/auth/register/
    IT->>IT: email / username not taken locally?
    IT->>Auth: POST /api/auth/register
    Auth->>Auth: create User (unvalidated) + validation token
    Auth->>Email: POST /api/email/validate
    alt email service unreachable
        Email--xAuth: error
        Auth-->>IT: 400 "Failed to send verification email"
        IT-->>Browser: 400
    else email accepted
        Email-->>Auth: 200 (SMTP send runs in background)
        Auth-->>IT: 201, user_id
        IT->>IT: create local User row (same id)
        alt local create fails
            IT->>Auth: DELETE /api/auth/internal/rollback/{user_id}
            IT-->>Browser: error
        else ok
            IT-->>Browser: 201
        end
    end

    Note over Browser,Email: user clicks the link in the mail

    Browser->>IT: POST /api/auth/email/validate/ (token)
    IT->>Auth: POST /api/auth/email/validate
    Auth->>Auth: mark user validated, consume token
    Auth-->>IT: 200, user_id
    IT->>IT: mark local User validated
    IT-->>Browser: 200
```

- **Small saga:** if issue-tracker can't create its mirror row, it calls auth's rollback endpoint so the two services never disagree about a user.
- **Email failure is now visible:** if auth can't reach the email service, register returns 400.
  - Catch: the auth user was already committed. The email is now taken, and the user must use **resend validation**. See [known limitations](../../known-limitations.md).
- **Validation link** → `FRONTEND_URL/email-validate?token=...`, valid 1 day.
- Until validated, login returns **403**.

## Login and refresh

```mermaid
sequenceDiagram
    participant Browser
    participant IT as issue-tracker
    participant Auth as auth

    Browser->>IT: POST /api/auth/login/
    IT->>Auth: POST /api/auth/login
    Auth->>Auth: verify password, active + validated?
    Auth->>Auth: store refresh token row
    Auth-->>IT: access token, refresh token, user
    IT-->>Browser: access token, refresh token, user

    Note over Browser,Auth: later, once the access token expires

    Browser->>IT: POST /api/auth/refresh/ (refresh token R1)
    IT->>Auth: POST /api/auth/refresh
    Auth->>Auth: check signature + R1 row active
    Auth->>Auth: revoke R1, store new R2
    Auth-->>IT: new access token + R2
    IT-->>Browser: new access token + R2
```

- After login, the browser sends `Authorization: Bearer <access token>` on every call. issue-tracker checks it **locally** — no call to auth.
- Access token lives 15 min; then the browser calls refresh.
- **Refresh rotates:** the old refresh token is revoked, a new one is returned. The browser must replace it — the old one now gets 401.
- Logout / logout-all revoke refresh-token rows. See [auth & security](../auth-and-security.md).
