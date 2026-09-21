# Flow: team → project → ticket → sprint/board

This is the core product loop. It happens entirely inside **issue-tracker** — no other service is involved in creating or moving a ticket, except for the notification side effect at the end.

Diagram source: [ticket-workflow.mmd](../../diagrams/flows/ticket-workflow.mmd).

```mermaid
sequenceDiagram
    participant Browser
    participant IT as issue-tracker
    participant Integ as integrations

    Browser->>IT: POST /api/teams/
    Browser->>IT: POST /api/teams/{id}/projects/
    Browser->>IT: POST /api/projects/{id}/sprints/
    Browser->>IT: POST /api/projects/{id}/tickets/
    IT->>IT: assign sequential ticket number (row-locked)
    Browser->>IT: PUT /api/tickets/{id}/  (status, assignee, sprint...)
    IT->>IT: diff old vs new fields
    alt assignee changed
        IT->>Integ: POST /api/events  (ticket.assigned)
    end
    alt other fields changed
        IT->>Integ: POST /api/events  (ticket.updated)
    end
    Browser->>IT: GET /api/projects/{id}/board/
    IT-->>Browser: tickets in the active sprint, grouped by status
```

A few things that are easy to miss:

- **A ticket only belongs to one sprint at a time**, and only one sprint per project can be `active`. Starting a sprint (`POST /api/sprints/{id}/start/`) and completing one (`.../complete/`) are dedicated actions because they have side effects — completing a sprint rolls unfinished tickets back to the backlog and pushes a bulk-update event.
- **Assigning a ticket and moving its status are both just field changes** on the same generic update endpoint — see [issue-tracker](../services/issue-tracker.md#ticket-assignment-and-status--theres-no-dedicated-endpoint) for why there's no separate `/assign` endpoint.
- **Deleting a ticket cascades**: its subtasks, their comments, and any attached files are cleaned up too. See the [cleanup flow](cleanup-flow.md).
- Every meaningful change is pushed to integrations as an event over HTTP: ticket created/updated/deleted, sprint started/completed, label added, comment created, membership added.
- What happens to that event next — Slack messages, in-app notifications, analytics reports — is entirely integrations' and analytics' concern. issue-tracker fires the event and moves on; it doesn't wait for or care about the outcome.
