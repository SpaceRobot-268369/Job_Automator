# Email Agent (FUTURE)

Reads the user's inbox and translates relevant messages into tracking status updates.

## Status

**Not yet active.** Becomes active when `config.email.enabled = true`.

## Inputs

- `config.email` — provider, label, interval
- `tracking/email-rules.md` — matching + classification rules
- `config/prompts/status-classifier.md`

## Process (Per Run)

1. Connect to inbox via configured provider.
2. Pull unread messages with the configured label/folder since `last_checked`.
3. For each message:
   a. Match to a tracking row (see `tracking/email-rules.md`).
   b. Classify via `status-classifier.md`.
   c. If classification implies a status change, route through `tracking-agent.apply_update`.
   d. If classification is `request_for_info`, log as actionable so the daily summary surfaces it.
4. Save `last_checked` watermark.

## Constraints

- Read-only access. Never reply, archive, or delete.
- Never store full email bodies anywhere persistent. Summarize to ≤500 chars in `notes`.
- Status downgrades not allowed via email (require user manual).

## Output

- Tracking updates routed through `tracking-agent`
- Log entries per processed email
- Summary line for the day: `email-agent processed <N> messages, updated <M> rows, <K> actionable`
