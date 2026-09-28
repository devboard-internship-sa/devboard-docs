# Flow: soft-delete and cross-service cleanup

Deleting in DevBoard is rarely one operation.

- issue-tracker **soft-deletes** its own rows (`deleted_at`).
- files and integrations own data that must go too — issue-tracker tells them.
- Order: **external config first, local soft-delete second, files last.** A failure early leaves everything intact; a failure late only leaves orphan files, never dangling webhooks.

Diagram sources: [cleanup-flow.mmd](../../diagrams/flows/cleanup-flow.mmd), [cleanup-flow-user.mmd](../../diagrams/flows/cleanup-flow-user.mmd).

## Deleting a project

```mermaid
sequenceDiagram
    participant Browser
    participant IT as issue-tracker
    participant Integ as integrations
    participant Files as files

    Browser->>IT: DELETE /api/projects/{id}/
    IT->>Integ: POST /api/internal/projects/{id}/cleanup (up to 3 tries)
    alt cleanup still failing
        Integ-->>IT: error
        IT-->>Browser: 502 (nothing deleted)
    else cleanup ok
        Integ-->>IT: 204 (channels + inbound webhooks removed)
        IT->>IT: soft-delete project → tickets → comments, sprints (up to 3 tries)
        alt soft-delete still failing
            IT-->>Browser: 400 (logged as RECONCILIATION FAILURE)
        else soft-delete ok
            IT->>Files: POST /api/internal/files/bulk-delete (collected file ids)
            IT-->>Browser: 204
        end
    end
```

1. **Integrations cleanup** — retried 3× (1 s, 2 s backoff). Still failing → 502, nothing touched.
2. **Local soft-delete** — cascades project → tickets → comments → sprints and collects the attached file ids. Retried 3× because integrations is already cleaned; if it still fails, it's logged as a reconciliation failure for manual follow-up.
3. **Files** — bulk delete by those ids, in chunks of 100 (retried 3×).
   - Chunk OK → local `EntityAttachment` rows removed.
   - Chunk failed or partial (207) → rows **kept** and logged, so they can be reconciled later.

**Deleting a team** — same shape, one level up:

- `POST /api/internal/projects/cleanup` with all active project ids of the team.
- Then soft-delete team → projects → tickets → comments → sprints, then bulk-delete files.

## Deleting a ticket

No other service needs to agree first:

- Soft-delete the ticket, all descendants (subtasks of subtasks too), their comments.
- Push `ticket.deleted`.
- Bulk-delete the attachments of those tickets/comments in files.

## Deleting a user account

```mermaid
sequenceDiagram
    participant Browser
    participant IT as issue-tracker
    participant Auth as auth
    participant Integ as integrations

    Browser->>IT: DELETE /api/users/{id}/
    IT->>IT: self or superadmin? owns no team/project?
    IT->>Auth: DELETE /api/auth/delete/{id} (forwards JWT)
    Auth->>Auth: revoke all sessions, soft-delete
    IT->>Integ: DELETE /api/users/{id}/notifications
    IT->>IT: remove memberships, soft-delete local User
    IT-->>Browser: 200
```

- Blocked up front if the user still **owns** a team or project → transfer ownership first.
- auth failing → its error is returned, nothing else happens.
- Notification cleanup failing → only logged; the account is still deleted.

## Why it all starts in issue-tracker

files and integrations don't know what a team or project is — only ids. issue-tracker is the only service that knows the full shape of what to clean, so every cleanup starts there and fans out.
