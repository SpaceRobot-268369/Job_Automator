# Workflow: Weekly Review

Pipeline health check. Runs once a week.

## Trigger

- Scheduled (default: Sunday evening)

## Steps

1. **Orchestrator** queries tracking:
   - Counts by status.
   - Applications older than 30 days still in `applied` (ghosting candidates).
   - Applications with no movement in 14 days but with prior interview activity (stale interviews).
   - Skipped roles with `mode_at_eval = standard` that would qualify under `desperate` (potential mode-switch signal).
2. **Orchestrator** auto-transitions:
   - `applied` rows older than `ghosted_threshold_days` (default 30) → `ghosted`.
3. Writes a richer summary: counts, trends, suggestions.

## Suggested User Decisions Surfaced in Summary

- "X applications hit the ghosted threshold this week."
- "Y queued roles haven't been applied to in 7+ days — daily cap may be too low."
- "Z roles were skipped under standard mode but would pass under desperate."
- "Pipeline conversion: applied → interview rate is N%."

## Outputs

- Tracking transitions for ghosted rows
- One rich summary log entry the user actually reads on Sunday
