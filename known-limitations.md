# Known limitations

An honest list of things that are unfinished, inconsistent, or worth knowing about before relying on them. Each service page has its own version of the items relevant to it; this page is just the cross-cutting summary.

## Auth and trust

- Service-to-service calls all share **one** internal secret (`X-Internal-Service-Key`). There's no per-service credential, so any service holding that value can call any other service's internal endpoints, including destructive ones (delete a user, bulk-delete files).
- Only issue-tracker validates end-user JWTs. If any other service's internal-key-gated endpoints were ever exposed directly to the internet, there'd be nothing stopping a caller from acting as any user id it chooses to send.
- No rate limiting anywhere in the system (login, password reset, webhook ingestion, etc.).
- Access tokens can't be revoked before they expire — only refresh tokens are tracked and can be killed.

## Reliability

- The email service sends fire-and-forget: a failed SMTP send is invisible to the caller and to the end user.
- integrations' outbound Slack/Discord delivery gives up after the first failure rather than actually retrying, despite being written to look like it retries.
- Redis stream consumers rely on automatic reclaim of stale messages rather than a retry cap or dead-letter queue — a message that keeps failing will be retried forever by whichever worker picks it up.

## Data hygiene

- Files that never reach the "confirm" step stay `pending` forever — there's no job that sweeps abandoned uploads.
- Duplicate file content (same checksum) is detected but not deduplicated.
- Expired/revoked auth tokens (refresh, password-reset, email-validation) are never purged from the database.

## Feature gaps

- **A ticket mention in a commit or PR/MR never notifies anyone.** integrations has no way to know who's assigned to or watching a ticket when it only has a GitHub/GitLab webhook payload to go on — it doesn't call issue-tracker to look that up. The event still reaches analytics and shows up on the ticket's activity feed; it just never becomes a Slack/Discord message or an in-app notification. See the [webhook flow](architecture/flows/webhook-notification-flow.md).
- The integrations service's README describes email as a notification channel; only Slack and Discord are actually implemented.
- Several event types reach analytics and are stored in MongoDB, but don't yet have aggregation logic into Postgres: label added/removed, team/project member-added, comment mentions, and `ticket.assigned` itself.
- There's no dedicated "assign ticket" or "transition ticket status" endpoint — both go through the generic ticket update. This is intentional, not an oversight, but worth knowing if you're looking for it.
- integrations never confirms with issue-tracker that a ticket key mentioned in a commit message actually exists before publishing the event — it trusts the regex match.
