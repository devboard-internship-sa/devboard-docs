# Flow: member added → email + notification

Adding someone to a team or project is the one flow where the new member hears about it **twice**: an email and an in-app notification.

Diagram source: [member-added-flow.mmd](../../diagrams/flows/member-added-flow.mmd).

```mermaid
sequenceDiagram
    participant Browser
    participant IT as issue-tracker
    participant Integ as integrations
    participant NotifW as notifications_worker
    participant Email as email
    participant SMTP

    Browser->>IT: POST /api/teams/{id}/members/ (email, role)
    IT->>IT: can manage members? user exists? not already a member? role ≠ owner
    IT->>IT: create TeamMembership
    IT->>Integ: POST /api/events (team.member_added, recipient_ids: [new member])
    Integ-->>IT: 202
    IT->>Email: POST /api/email/member-assign (up to 3 tries)
    Email-->>IT: 200
    IT-->>Browser: 201
    Email->>SMTP: send member_added.html (background)
    Integ->>NotifW: via Redis stream
    NotifW->>NotifW: Notification row for the new member
```

- **Lookup is by email**, against issue-tracker's local user mirror. Unknown or deleted user → 404.
- **Owner can't be granted here** — ownership only changes through `/transfer-ownership/`.
- **Projects work the same way** (`POST /api/projects/{id}/members/`), with one extra rule: the user must already be in the project's team. Event: `project.member_added`.
- **Both side effects are best-effort.** The membership is already saved:
  - event push fails after retries → logged, no notification;
  - email service fails after retries → logged, no mail;
  - SMTP fails → only email's logs know.
- analytics stores the event in MongoDB (project activity feed) but doesn't aggregate it.
