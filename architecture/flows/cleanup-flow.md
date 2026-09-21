# Flow: soft-delete and cross-service cleanup

Deleting something in DevBoard is rarely a single operation.

issue-tracker keeps most of its own data as **soft-deleted** — a `deleted_at` timestamp, not a real row removal. But it also has to reach out to the files and integrations services to clean up things *they* own.

It does that cross-service cleanup *before* touching its own data. That way, a failure partway through leaves things recoverable rather than half-gone.

## Deleting a project

Diagram source: [cleanup-flow.mmd](../../diagrams/flows/cleanup-flow.mmd).

```mermaid
sequenceDiagram
    participant Browser
    participant IT as issue-tracker
    participant Integ as integrations
    participant Files as files

    Browser->>IT: DELETE /api/projects/{id}/
    IT->>Integ: POST /api/internal/projects/{id}/cleanup
    alt cleanup fails
        Integ-->>IT: error
        IT-->>Browser: 502 (nothing deleted)
    else cleanup succeeds
        Integ-->>IT: ok (channels + inbound webhooks removed)
        IT->>IT: soft-delete project, its tickets, comments, sprints
        IT->>Files: entity-cleanup (attachment files for those tickets/comments)
        IT-->>Browser: 204
    end
```

If integrations' cleanup fails, issue-tracker stops right there and returns an error. It deliberately won't soft-delete the project locally while integrations still has channels/webhooks pointing at it.

Only once that step succeeds does it cascade the soft-delete through tickets, sprints, and comments, and ask files to remove any attached files.

Deleting a **team** works the same way, one level up — it cleans up integrations config for every project in the team first, then cascades the soft-delete down through projects → tickets → comments → sprints.

## Deleting a ticket

A ticket delete cascades locally, without needing to ask any other service first for permission: it soft-deletes the ticket, every descendant ticket (subtasks of subtasks included), and their comments, then tells the files service to delete any attachments on those tickets/comments.

## Deleting a user account

```mermaid
sequenceDiagram
    participant IT as issue-tracker
    participant Auth as auth
    participant Integ as integrations

    IT->>IT: check user doesn't own any team/project
    IT->>Auth: DELETE /api/auth/delete/{user_id}
    Auth->>Auth: revoke all sessions, soft-delete
    IT->>Integ: delete user's notifications
    IT->>IT: remove memberships, soft-delete local User row
```

Account deletion is blocked upfront if the user still owns a team or project — ownership has to be transferred first. Otherwise, it revokes the user's sessions in auth, clears their integrations notifications, and soft-deletes the local copy.

## Why this matters

None of the "downstream" services (files, integrations) know anything about teams or projects. They only know about entity ids they were told about.

issue-tracker is the only place that understands the full shape of what needs to be cleaned up. That's why every cleanup flow starts there and fans out, rather than any other service reacting to a deletion on its own.
