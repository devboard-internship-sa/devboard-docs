# DevBoard — Architecture Docs

DevBoard is a small "Jira-lite":

- teams own projects,
- projects hold tickets, sprints and labels,
- tickets have comments, mentions and attachments,
- on top: in-app notifications, Slack/Discord messages, Git webhooks and reports.

It's built as **seven independent backend services**. This repo documents them as they exist in code today — what each does, how they talk, where data lives, and how the main journeys flow end to end.

## Start here

- [Architecture overview](architecture/overview.md) — services, data stores, how they connect, what breaks when one is down.
- [Auth & security](architecture/auth-and-security.md) — user JWTs, service-to-service key, where permissions are checked.
- [Data map](architecture/data.md) — what lives in Postgres, MongoDB, Redis and MinIO, and why.

## Services

| Service | What it owns | Stack |
|---|---|---|
| [issue-tracker](architecture/services/issue-tracker.md) | Teams, projects, tickets, sprints, labels, comments, attachment links. **Front door**: proxies everything else | Django + DRF, PostgreSQL |
| [auth](architecture/services/auth.md) | Accounts, passwords, JWTs, reset/validation tokens | FastAPI, PostgreSQL |
| [files](architecture/services/files.md) | Attachment metadata, presigned upload/download | FastAPI, PostgreSQL, MinIO |
| [integrations](architecture/services/integrations.md) | Git webhooks, Slack/Discord, in-app notifications, the event stream | Flask, PostgreSQL, Redis Streams |
| [email](architecture/services/email.md) | Validation, password-reset and member-added mails | FastAPI, SMTP (no database) |
| [analytics](architecture/services/analytics.md) | Reports (velocity, burndown, activity, summary) and activity feeds | FastAPI, MongoDB, PostgreSQL, Redis Streams |
| [chat](architecture/services/chat.md) | AI assistant — answers questions about a project, can create and update tickets | FastAPI, Gemini (Google GenAI), MCP |

## End-to-end flows

- [Register, validate, login, refresh](architecture/flows/auth-flow.md)
- [Team → project → ticket → sprint/board](architecture/flows/ticket-workflow.md)
- [Member added → email + notification](architecture/flows/member-added-flow.md)
- [File upload](architecture/flows/file-upload-flow.md)
- [Comment + mention → notification](architecture/flows/comment-mention-flow.md)
- [Inbound Git webhook → mention → notification](architecture/flows/webhook-notification-flow.md)
- [Event → stored → report out (analytics pipeline)](architecture/flows/analytics-pipeline-flow.md)
- [Chat message → Gemini → tool calls → reply](architecture/flows/chat-flow.md)
- [Soft-delete and cross-service cleanup](architecture/flows/cleanup-flow.md)

## Diagrams

- All diagrams are Mermaid, embedded in their page.
- Editable sources live in [diagrams/](diagrams/), one file per diagram.

## Known gaps

[known-limitations.md](known-limitations.md) — what's unfinished, inconsistent, or worth knowing before you rely on it.
