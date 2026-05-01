# Workflow: Intake

Process partial rows users have added manually to the tracking backend (e.g. pasted a URL into Notion).

## Trigger

- Run automatically at the start of every `daily-search` workflow.
- Can be invoked standalone if the user adds a URL and asks to process it now.

## Steps

1. **Orchestrator** calls `tracking.list_incomplete()` (per `tracking/intake-rules.md`).
2. For each incomplete row:
   a. **enrichment-agent** fetches JD + fills empty fields → status `enriched`.
   b. **evaluator-agent** scores fit → status `evaluated`.
   c. Based on score vs threshold → status `queued` or `skipped`.
3. **Orchestrator** logs per-row outcomes and a summary line:
   ```
   Intake: <N> incomplete rows processed, <M> queued, <K> skipped, <F> failed.
   ```

## Bare-Mention Path

If the user says "apply to <url>" in chat without writing to tracking:
1. **Orchestrator** calls `tracking-agent.apply_create({ source: "user", url, status: "discovered" })`.
2. Continues with the same intake steps above.

## Outputs

- Updated tracking rows (enriched → evaluated → queued/skipped)
- Per-row log entries
- One summary line in the daily log

## Failure Handling

Per-row failures are isolated. A blocked enrichment leaves the row at `discovered` and surfaces in the daily summary so the user can fill manually.
