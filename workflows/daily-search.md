# Workflow: Daily Search

The main daily run: discover, enrich, evaluate, queue.

## Trigger

- Scheduled (default: once per day)
- User-invoked

## Steps

1. **Orchestrator** loads `config/settings.md`. Aborts if invalid.
2. Run `workflows/intake.md` (handles user-dropped rows first).
3. **search-agent** discovers new postings on enabled platforms → writes `discovered` rows to tracking.
4. For each new `discovered` row:
   a. **enrichment-agent** fills schema fields → `enriched`.
   b. **evaluator-agent** scores fit → `evaluated`.
   c. Threshold check → `queued` or `skipped`.
5. **Orchestrator** writes daily summary via `logging.append_summary`.

## What This Does NOT Do

This workflow does not submit applications. It only fills the queue. The `apply` workflow drains the queue.

The split exists so that:
- Search and submission can run on different schedules.
- The user can review the queue (e.g. in Notion) before applications are sent if `require_user_confirm_before_submit` is on.

## Outputs

- New tracking rows
- Updated statuses across many rows
- Per-row log entries
- One summary entry at the end of the run
