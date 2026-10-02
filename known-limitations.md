# Known limitations

Honest list of what's unfinished or worth knowing before relying on it. Service pages have their own short lists; this is the cross-cutting summary.

## Auth and trust

- **One shared internal key** (`X-Internal-Service-Key`) for every service. Whoever holds it can call any internal endpoint — delete users, bulk-delete files, send mail.
- **Only issue-tracker (and auth, for a few routes) checks JWTs.** If files, integrations, email or analytics were exposed directly, a caller could act as any user id.
- **No rate limiting** anywhere (login, password reset, resend validation, webhooks).
- **Access tokens can't be revoked** before they expire (15 min). Only refresh tokens are tracked.
- **Refresh rotation has no reuse detection.** An old refresh token is rejected, but replaying it doesn't kill the user's other sessions.

## Reliability

- **Events are pushed inline, with no outbox.** issue-tracker retries 3×, then logs and drops the event. When integrations or Redis is down, requests get slower and events are lost.
- **SMTP failures are invisible.** email answers 200 before sending; a failed send only shows in its logs.
- **Register can leave a half-created user.** If the email service is down, auth has already committed the user; register returns 400 but the email is taken. Workaround: resend validation.
- **Stream consumers have no retry cap or dead-letter queue.** A message that keeps failing (e.g. a dead Slack webhook) is reclaimed and retried forever, and re-posts to channels that already succeeded.
- **Delete chains can partly fail.** If the local soft-delete fails after integrations was already cleaned, it's only logged (`RECONCILIATION FAILURE`). Files that fail to delete keep their `EntityAttachment` rows for later reconciliation — nothing retries them automatically.

## Data hygiene

- Uploads that never reach confirm stay `pending` forever.
- Duplicate file content (same checksum) is detected, not deduplicated.
- Expired/revoked auth tokens (refresh, reset, validation) are never purged.

## Feature gaps

- **A ticket mention in a commit/PR/MR never notifies anyone.** Git payloads carry no DevBoard user, and integrations doesn't ask issue-tracker who's assigned. It only shows on the ticket's activity feed. See the [webhook flow](architecture/flows/webhook-notification-flow.md).
- **Ticket keys from Git aren't validated** by integrations — whatever matches the regex is published. analytics drops unknown keys.
- **Not aggregated by analytics** (MongoDB only): label added/removed, team/project member added, `comment.mentioned`, `ticket.assigned`.
- **Only three events reach Slack/Discord** (`sprint.started`, `sprint.completed`, `ticket.assigned`), and only those three get audit-log rows.
- **No dedicated assign or status endpoint** — both are generic ticket updates. Intentional.
- **Chat sessions are in-memory only.** A restart or redeploy wipes every conversation. There is no message history, no persistence, and no way to resume a session after the process is restarted.
- **One Gemini session per `(project_id, user_id)` for the lifetime of the process.** There is no TTL or eviction — a long-running process accumulates sessions in memory indefinitely.
- **Chat write tools (create/update ticket, create label) have no server-side confirmation step.** The confirmation is enforced only through the system prompt — Gemini is instructed to ask the user before acting, but there is no hard gate in the API.
