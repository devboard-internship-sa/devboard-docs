# Flow: team → project → ticket → sprint/board

The core product loop. Everything happens in **issue-tracker**; the only other service involved is integrations, which receives an event after each meaningful change.

Diagram source: [ticket-workflow.mmd](../../diagrams/flows/ticket-workflow.mmd).

```mermaid
sequenceDiagram
    participant Browser
    participant IT as issue-tracker
    participant Integ as integrations

    Browser->>IT: POST /api/teams/
    Browser->>IT: POST /api/teams/{id}/projects/
    Browser->>IT: POST /api/projects/{id}/sprints/
    IT->>Integ: POST /api/events (sprint.created)
    Browser->>IT: POST /api/projects/{id}/tickets/
    IT->>IT: validate hierarchy + assignee, next number (row lock)
    IT->>Integ: POST /api/events (ticket.created)
    Browser->>IT: PUT /api/tickets/{id}/ (status, assignee, sprint...)
    IT->>IT: diff old vs new fields
    IT->>Integ: POST /api/events (ticket.updated)
    opt assignee changed to someone else
        IT->>Integ: POST /api/events (ticket.assigned, recipient = assignee)
    end
    Browser->>IT: POST /api/sprints/{id}/start/
    IT->>Integ: POST /api/events (sprint.started, recipients = project members)
    Browser->>IT: GET /api/projects/{id}/board/
    IT-->>Browser: active sprint tickets, grouped by status
    Browser->>IT: POST /api/sprints/{id}/complete/
    IT->>IT: unfinished tickets → backlog
    IT->>Integ: POST /api/events (sprint.completed)
    IT->>Integ: POST /api/events (ticket.bulk_updated, rolled-over tickets)
```

Easy to miss:

- **Members are added by email**, not user id. Team first, then project (project members must be in the team). Each add sends a `*.member_added` event **and** a "you've been added" mail through the email service.
- **Assignee must be an active project member**, checked on create and update.
- **One active sprint per project.** Starting a second one → 400.
- **Assign and status change are plain field updates** — no `/assign` endpoint. See [issue-tracker](../services/issue-tracker.md#assignment-and-status--no-dedicated-endpoint).
- **Assigning yourself** doesn't fire `ticket.assigned`.
- **Bulk update** (`PUT /api/projects/{id}/tickets/`) sends one `ticket.bulk_updated` plus one `ticket.assigned` for the batch.
- **Deleting a ticket cascades** to subtasks, comments and files — see the [cleanup flow](cleanup-flow.md).

## What happens to the events

- Each push is **inline**: issue-tracker waits for integrations (202), retrying 3× on failure. After that the event is logged and dropped; the user's request still succeeds.
- From there, integrations and analytics take over:
  - Slack/Discord — only `sprint.started`, `sprint.completed`, `ticket.assigned`.
  - In-app notifications — any event with recipients.
  - Analytics — every event.
- Next steps: [comment + mention flow](comment-mention-flow.md), [analytics pipeline](analytics-pipeline-flow.md).
