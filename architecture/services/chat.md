# Chat

## What it is

An AI assistant service that answers questions about a project and can take actions on it.

- The browser reaches it **only through issue-tracker**, which checks project access and proxies the call — the same pattern as analytics.
- Each conversation is scoped to a single `(project_id, user_id)` pair. Sessions are held in memory for the lifetime of the process.
- It uses **Gemini** (Google GenAI) as the language model and **MCP** to expose issue-tracker data as callable tools. Gemini decides which tools to call; the service executes them and feeds the results back.

- **Stack:** FastAPI, Google GenAI (Gemini), MCP v2.2.0. Port 8006.
- **Data store:** none. Session state lives in a process-level dictionary.
- **How it fits in:** reads and writes issue-tracker data through the user's own JWT, forwarded by the proxy. Never talks to analytics, auth, or any other service directly.

Runs as a **single process** — API only, no workers.

## Responsibilities

- Maintain a persistent Gemini chat session per `(project_id, user_id)`.
- Serve the MCP tool catalogue over SSE (`/mcp`) so external clients can connect directly if needed.
- Execute tool calls Gemini requests, collecting all parallel calls in a single turn before sending results back.
- Return a plain-text reply once Gemini has no further tool calls to make.

## Endpoint

Requires both the internal service key and a valid user JWT. Called only by issue-tracker.

| Endpoint | What it does | issue-tracker route |
|---|---|---|
| `POST /api/chat/projects/{project_id}/` | Send a message; get a reply | `/api/projects/{id}/chat/` |

## MCP tools

The tools are registered on an in-process MCP server and exposed over SSE. Gemini uses them as function calls.

**Read tools** — all call issue-tracker with the user's forwarded JWT:

| Tool | What it fetches |
|---|---|
| `get_project_sprints` | Sprint list with IDs, names, dates, status. Used to resolve sprint names to UUIDs before other calls |
| `get_burndown_report` | Daily actual vs ideal burndown for a sprint |
| `get_velocity_report` | Completed story points per sprint |
| `get_project_summary` | 7-day daily snapshot: ticket counts by status + points completed |
| `get_activity_report` | Per-user totals and daily breakdown over a date range |
| `get_project_tickets` | Ticket list with optional filters (status, type, priority, sprint, assignee) |
| `get_project_board` | All tickets in the currently active sprint |
| `get_project_activity` | Chronological project event feed |
| `get_project_members` | Members as a `{uuid: full_name}` map — used to resolve IDs to names in responses |
| `get_project_labels` | Label list with IDs, names, colours — used to resolve names to UUIDs before creating tickets |

**Write tools** — confirm with the user before calling; all mutate issue-tracker data through the forwarded JWT:

| Tool | What it does |
|---|---|
| `create_ticket` | Creates a new ticket in a project. All name → UUID resolution (labels, assignee, sprint) must happen first |
| `update_ticket` | Updates any fields of an existing ticket. Requires the ticket UUID — resolved from title or number via `get_project_tickets` if not known |
| `create_label` | Creates a new label in a project |

## How sessions work

On the first message from a `(project_id, user_id)` pair, the service creates a Gemini chat session with the system prompt and the full tool catalogue, then prepends the project ID and user ID to the message as context. Subsequent messages reuse the same session object, so Gemini retains conversation history.

Model selection falls back through a list — if the first model is unavailable the service tries the next one before failing.

A session is dropped and recreated on the next request if the Gemini call raises an unexpected error.

## When a dependency is down

| Down | Effect |
|---|---|
| **chat** | `/api/projects/{id}/chat/` returns 503 from issue-tracker's proxy. Everything else unaffected |
| **issue-tracker** | Tool calls fail — Gemini receives error results and cannot answer data questions. The chat endpoint itself is still reachable |
| **Gemini API** | Session creation or message send fails; service returns 503 |
