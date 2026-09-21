# DevBoard — Architecture Docs

DevBoard is a small "Jira-lite" product: teams own projects, projects contain tickets organized into sprints, tickets have comments/labels/attachments, and there's a notification/activity layer on top plus basic reporting. It's built as six independent backend service. This repo documents the system as it exists in the code today: what each service does, how they talk to each other, where data lives, and how the main user journeys flow through the system end to end.

## Start here

- [Architecture overview](architecture/overview.md) — the services, their data stores, and how the pieces connect.
- [Auth & security](architecture/auth-and-security.md) — how a logged-in user's identity flows through the system, and how services trust each other.
- [Data map](architecture/data.md) — what lives in Postgres, MongoDB, Redis, and MinIO, and why.

## Services

| Service | What it owns | Stack |
|---|---|---|
| [issue-tracker](architecture/services/issue-tracker.md) | Teams, projects, tickets, sprints, labels, comments, attachment records | Django + DRF, PostgreSQL |
| [auth](architecture/services/auth.md) | User accounts, login sessions, password/email tokens | FastAPI, PostgreSQL |
| [files](architecture/services/files.md) | File/attachment storage | FastAPI, PostgreSQL, MinIO |
| [integrations](architecture/services/integrations.md) | GitHub/GitLab webhooks, Slack/Discord notifications, in-app notifications | Flask, PostgreSQL, Redis Streams |
| [email](architecture/services/email.md) | Transactional emails (password reset, email validation, member-added) | FastAPI, SMTP (no database) |
| [analytics](architecture/services/analytics.md) | Activity feeds and computed reports (velocity, burndown, snapshots) | FastAPI, MongoDB, PostgreSQL, Redis Streams |

## End-to-end flows

- [Register, login, refresh](architecture/flows/auth-flow.md)
- [Team → project → ticket → sprint/board](architecture/flows/ticket-workflow.md)
- [File upload](architecture/flows/file-upload-flow.md)
- [Comment + mention → notification](architecture/flows/comment-mention-flow.md)
- [Inbound Git webhook → mention → notification](architecture/flows/webhook-notification-flow.md)
- [Event → stored → report out (analytics pipeline)](architecture/flows/analytics-pipeline-flow.md)
- [Soft-delete and cross-service cleanup](architecture/flows/cleanup-flow.md)

## Diagrams

Every diagram in this repo is Mermaid, embedded directly in its page. The editable source for each one also lives under [diagrams/](diagrams/), mirroring the architecture and flow pages one-to-one.

## Known gaps

See [known-limitations.md](known-limitations.md) for the honest list of things that are unfinished, inconsistent, or worth knowing about before you rely on them.
