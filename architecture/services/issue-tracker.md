# issue-tracker

## What it is

The core domain service, and the front door of the system. It owns teams, projects, tickets, sprints, labels, and comments, and it's the only service the browser talks to directly for most flows — it proxies auth, file uploads, and notification-related calls to the right backend service rather than exposing those services to the frontend.

- **Stack:** Django + Django REST Framework, PostgreSQL. Everything is served as async views over ASGI. Port 8000, API docs at `/api/docs`.
- **Data store:** its own Postgres database. Besides the domain entities, it keeps a local `User` table that mirrors auth's user records (same id, kept in sync at register/create/delete time) — attachment *metadata* only (the actual file lives in the files service), and no local models at all for the integrations-proxy parts.
- **How it fits in:** calls auth (credentials), files (attachments), and integrations (webhooks, channels, notifications, and pushing domain events) over HTTP, using the shared internal service key. It's also where a user's JWT is checked — see [auth & security](../auth-and-security.md).

## The domain model

- **Teams** — `Team` + `TeamMembership` (role: owner/admin/member).
- **Projects** — `Project` (scoped to a team, has a short key like `DEV`) + `ProjectMembership` (role: owner/project_admin/contributor/viewer, which can also be inherited from the team role).
- **Tickets** — epics, stories, tasks, bugs, and subtasks. Hierarchy rules are enforced at the model level: an epic can't have a parent, a story/task/bug can only be parented to an epic, a subtask must have a parent and can only attach to a story/task/bug, and parenting across projects is blocked outright. Each ticket gets a sequential per-project number (e.g. `DEV-123`), assigned under a row lock so concurrent creates never collide.
- **Sprints** — one active sprint per project at a time (enforced by a database constraint, not just application logic). Starting and completing a sprint are their own actions; everything else about a ticket is not.
- **Labels** — per-project, case-insensitively unique names with a colour.
- **Comments** — on tickets, author-only edit/delete.
- **Attachments** — just a pointer (`file_id`) into the files service, plus who uploaded it and what it's attached to.

## Ticket assignment and status — there's no dedicated endpoint

This is worth calling out explicitly: there is no `/assign` route, and no dedicated status-transition route either.

Both assignment and status changes go through the same generic ticket update:

- `PUT /api/tickets/{ticket_id}/` — update any field on one ticket, including `assignee_id` and `status`.
- `PUT /api/projects/{project_id}/tickets/` — bulk-update `sprint_id`, `status`, or `assignee_id` across a list of ticket ids.

When either of those detects that `assignee_id` changed, it fires the same "ticket assigned" event that a dedicated endpoint would have. It's a side effect of a normal update, not a separate action.

Sprints are the exception. Starting and completing a sprint *do* have their own endpoints (`POST /api/sprints/{id}/start/`, `.../complete/`), because those transitions carry extra side effects — releasing unfinished tickets to the backlog, and enforcing that only one sprint per project is active at a time.

## Main endpoint groups

| Area | Examples |
|---|---|
| Teams | `POST/GET /api/teams/`, `/api/teams/{id}/members/`, `/api/teams/{id}/transfer-ownership/` |
| Projects | `GET/POST /api/teams/{id}/projects/`, `/api/projects/{id}/members/` |
| Tickets | `POST/GET /api/projects/{id}/tickets/`, `PUT /api/tickets/{id}/`, `/api/projects/{id}/backlog/`, `/api/projects/{id}/board/` |
| Sprints | `POST/GET /api/projects/{id}/sprints/`, `/api/sprints/{id}/start/`, `/complete/` |
| Labels | `POST/GET /api/projects/{id}/labels/`, `/api/tickets/{id}/labels/` |
| Comments | `POST/GET /api/tickets/{id}/comments/` |
| Attachments | `POST /api/attachments/upload-url/`, `/confirm/`, `/download/` — proxies to files |
| Auth proxy | `POST /api/auth/register/`, `login/`, `refresh/`, etc. — proxies to auth |
| Integrations proxy | `/api/projects/{id}/channels/`, `/webhooks/inbound/`, `/api/users/{id}/notifications/` — proxies to integrations |

## Permissions

Role checks happen in two dedicated permission classes, not scattered through the views.

- `HasTeamPermission` — looks up the caller's role on the team, then checks it against a fixed permission map (who can view, edit, delete, manage members, transfer ownership, create a project).
- `HasProjectPermission` — same idea at the project level. A project role can also be *inherited* from the team role (a team owner is automatically a project owner), so a membership row isn't always the deciding factor.

Super admins bypass both checks entirely — that's the one place `global_role` (from the JWT, see [auth & security](../auth-and-security.md)) matters inside this service.

Attachments don't use either permission class. They go through a separate, entity-based access check instead, since "can this user attach a file to this ticket" isn't quite the same question as "can this user edit this ticket."

## Notable gaps

- There's no Analytics client in this service at all — it doesn't call analytics directly, and it doesn't publish to Redis. Every event that reaches analytics gets there via integrations, not straight from issue-tracker.
- Account/team/project deletion involves multi-step cross-service cleanup with rollback if a step fails. See the [cleanup flow](../flows/cleanup-flow.md) — if you're debugging a "half-deleted" team or project, that's the place to look.
