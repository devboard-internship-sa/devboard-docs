# Issue-tracker

## What it is

The core domain service **and** the front door. The browser only talks to issue-tracker; it proxies auth, files, integrations and analytics calls after doing its own permission checks.

- **Stack:** Django + DRF, async views over ASGI, PostgreSQL, httpx. Port 8000, API docs at `/api/docs`.
- **Data store:** own Postgres — domain entities, `EntityAttachment` pointers, and a local `User` mirror of auth's users (same id).
- **How it fits in:** calls every other service over HTTP with the internal service key. Validates user JWTs locally — see [auth & security](../auth-and-security.md).

## The domain model

- **Teams** — `Team` + `TeamMembership` (owner / admin / member).
- **Projects** — belong to a team, have a short key (`DEV`). `ProjectMembership` (owner / project_admin / contributor / viewer), can be inherited from the team role. A user must be in the team before joining a project.
- **Tickets** — epic, story, task, bug, subtask.
  - Hierarchy enforced in the model: epic has no parent; story/task/bug → epic only; subtask must have a story/task/bug parent; no cross-project parents.
  - Sequential per-project number (`DEV-123`), assigned under a row lock.
- **Sprints** — one active sprint per project (DB constraint). Start and complete are dedicated actions.
- **Labels** — per project, case-insensitive unique name + colour.
- **Comments** — on tickets, author-only edit/delete, `@username` mentions.
- **Attachments** — `file_id` + uploader + entity. The file lives in the files service.

## Assignment and status — no dedicated endpoint

- `PUT /api/tickets/{id}/` — update any field, including `assignee_id` and `status`.
- `PUT /api/projects/{id}/tickets/` — bulk update `sprint_id`, `status` or `assignee_id` for many tickets.

If `assignee_id` changed, a `ticket.assigned` event fires as a side effect (not when you assign yourself).

Sprints are the exception: `POST /api/sprints/{id}/start/` and `.../complete/` exist because they have side effects (single-active-sprint rule, rolling unfinished tickets back to the backlog).

## Main endpoint groups

All list endpoints are paginated: `limit` (1–100, default 20) + `offset`, response `{items, total, limit, offset}`.

| Area | Examples |
|---|---|
| Users | `GET/POST /api/users/` (superadmin), `GET/PUT/DELETE /api/users/{id}/` |
| Teams | `/api/teams/`, `/api/teams/{id}/members/` (add by **email**), `/transfer-ownership/` |
| Projects | `/api/teams/{id}/projects/`, `/api/projects/{id}/members/` (add by **email**), `/transfer-ownership/` |
| Tickets | `/api/projects/{id}/tickets/`, `/api/tickets/{id}/`, `/children/`, `/api/projects/{id}/backlog/`, `/board/` |
| Sprints | `/api/projects/{id}/sprints/`, `/api/sprints/{id}/start/`, `/complete/` |
| Labels | `/api/projects/{id}/labels/`, `/api/tickets/{id}/labels/` |
| Comments | `/api/tickets/{id}/comments/`, `/api/comments/{id}/` |
| Attachments → files | `/api/attachments/upload-url/`, `/{id}/confirm/`, `/{id}/download/`, `/download-urls/` |
| Auth → auth | `/api/auth/register/`, `login/`, `refresh/`, `logout/`, `password/...`, `email/validate/` |
| Integrations → integrations | `/api/projects/{id}/channels/`, `/webhooks/inbound/`, `/api/users/{id}/notifications/...` |
| Analytics → analytics | `/api/projects/{id}/reports/velocity/`, `summary/`, `activity/`, `burndown/`, `/api/projects/{id}/analytics/`, `/api/tickets/{id}/analytics/` |

The proxy groups have no local models. Before proxying they check permissions and that the project / sprint / ticket / user actually exists (404 otherwise).

## Calls to other services

| To | What | Failure handling |
|---|---|---|
| auth | Every `/api/auth/*` route, user create/delete | Error passed through to the browser |
| files | Upload URL, confirm, download, delete, bulk delete | Deletes retried 3× |
| integrations | Domain events, channel/webhook/notification proxy, cleanup | Events and cleanup retried 3× with backoff |
| analytics | Reports and activity feeds (GET only) | 503 if unreachable |
| email | `member-assign` after a team/project member is added | Retried 3×, then logged and ignored |

Events are sent **inline**, inside the request. If integrations is down the request waits through the retries, then succeeds anyway — the event is lost.

## Who gets notified

issue-tracker decides `recipient_ids` when it builds the event:

| Event | Recipients |
|---|---|
| `ticket.assigned` | The new assignee |
| `comment.mentioned` | Mentioned users who are project members (on edit: only newly mentioned ones) |
| `sprint.started`, `sprint.completed` | Every project member except the actor |
| `team.member_added`, `project.member_added` | The added user |
| Everything else | Nobody (analytics only) |

## Permissions

- `HasTeamPermission` — caller's team role vs a fixed permission map (view, edit, delete, manage members, transfer ownership, create project).
- `HasProjectPermission` — same at project level, with inheritance from the team role.
- Super admins bypass both (`global_role` from the JWT).
- Attachments use a separate entity-based check, plus "only the uploader can confirm".

## Notable gaps

- No outbox for events: a failed push after retries is just logged.
- Deletion is a multi-service chain with retries and reconciliation — see the [cleanup flow](../flows/cleanup-flow.md) if something looks half-deleted.
