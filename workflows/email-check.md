# Workflow: Email Check (FUTURE)

Reads inbox, updates tracking statuses based on email content.

## Status

**Not yet active.** Becomes active when `config.email.enabled = true`.

## Trigger

- Scheduled per `config.email.check_interval_hours`

## Steps

1. **Orchestrator** loads `config`. If `email.enabled = false`, no-op.
2. **email-agent** pulls new messages since last watermark.
3. For each message:
   a. Match to a tracking row (rules in `tracking/email-rules.md`).
   b. Classify (interview / rejection / offer / etc.).
   c. If status change implied → route through `tracking-agent.apply_update`.
   d. If actionable (request for info, etc.) → log + flag for daily summary.
4. Persist watermark.
5. Summary entry: `Email check: <N> messages, <M> rows updated, <K> actionable items for you.`

## Outputs

- Tracking rows transitioned (e.g. `applied → interview`)
- Log entries per processed email
- Summary entry, with actionable items called out at the top
