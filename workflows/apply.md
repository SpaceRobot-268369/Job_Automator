# Workflow: Apply

Drains the `queued` rows: tailors CV → submits → updates tracking.

## Trigger

- Scheduled (default: shortly after `daily-search`)
- User-invoked

## Steps

1. **Orchestrator** loads `config`. Computes today's remaining cap:
   ```
   cap = daily_max_<mode> - (applications already submitted today)
   ```
2. `tracking.list_by_status("queued")` → ordered by `fit_score` desc.
3. If `config.behavior.require_user_confirm_before_submit`: surface the top-`cap` list to the user; await confirmation.
4. For each row up to `cap`:
   a. **cv-agent** tailors CV → writes `cv/tailored/<job_id>.md` (and cover letter if enabled).
   b. **submit-agent** submits → updates row status to `applied`, writes `database/applications/<job_id>.md`.
   c. Per-row log entry.
5. Rows beyond `cap` stay at `queued` for tomorrow.
6. **Orchestrator** writes summary entry.

## Failure Handling

- CV tailoring fails → log + skip; row stays queued.
- Submission fails → log + skip; row stays queued. After 3 across-run failures, append note for user attention.
- Daily cap reached mid-loop → stop submitting, log "cap reached, N rolled over".

## Outputs

- New files under `cv/tailored/`
- New files under `database/applications/`
- Tracking rows transitioned to `applied`
- Summary log entry
