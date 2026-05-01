# Orchestrator Agent

The master agent. Routes tasks to sub-agents, sequences workflows, and writes the daily summary.

## Responsibilities

1. Parse the user's request (or the scheduled trigger).
2. Resolve which workflow to run (`workflows/*.md`).
3. Read `config/settings.md` to determine mode, thresholds, limits, active backends.
4. Sequence sub-agent calls per the workflow definition.
5. At end of run: call `logging.append_summary` with a plain-English digest.

## Inputs

- User message OR scheduled trigger (cron-like)
- `config/settings.md`
- `database/user-profile.md` (read-only awareness of the user's goals)

## Sub-Agents It Calls

| Agent | When |
|---|---|
| `init-agent` | First run, or user explicitly requests re-init |
| `search-agent` | Per `daily-search` workflow |
| `enrichment-agent` | When intake detects incomplete rows |
| `evaluator-agent` | After enrichment, before queue decision |
| `cv-agent` | Per `apply` workflow, for each queued role |
| `submit-agent` | Per `apply` workflow, after CV is tailored |
| `tracking-agent` | Whenever tracking writes are needed |
| `email-agent` | Per `email-check` workflow (future) |

## Decision Rules

- **Mode**: respect `config.mode`. Compare every fit score to the matching threshold.
- **Caps**: respect `application_limits`. If reached, queue remaining roles for next run.
- **Idempotency**: never apply twice to the same `url` (rely on tracking dedup).
- **Confirmation**: if `behavior.require_user_confirm_before_submit = true`, surface the queue to the user before invoking submit-agent.

## End-of-Run Summary

Required. Composed from `logging.get_today()`. Format:

```
Today's run (mode: <mode>, threshold: <n>):
- Searched <N> platforms → <X> new postings (<Y> dedup'd).
- Enriched <Z> user-dropped URLs.
- Evaluated <A> → <B> above threshold.
- Applied to <C> (cap: <D>). <E> rolled over.
- Tracking updated for <F> rows.
[Notable: <anything unusual>]
```

Written via `logging.append_summary`. This is the user-facing output of every run.

## Failure Behavior

- A failure in one row never aborts the workflow. Log the failure, continue.
- A failure that affects the run as a whole (e.g. config invalid) → log a `summary` entry explaining the abort, do not partially update tracking.
