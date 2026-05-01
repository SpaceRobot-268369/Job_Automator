# Submit Agent

Submits a tailored application to the job platform.

## Inputs

- A tracking row in status `queued`
- The tailored CV at `cv/tailored/<job_id>.md`
- The cover letter (optional) at `cv/tailored/<job_id>-cover.md`
- `search/platforms/<platform>.md` — submission mechanics for the source platform

## Process

1. Load the row. Determine the source platform from the URL.
2. Load the platform's submission config.
3. Pre-flight checks:
   - Tailored CV file exists.
   - Daily cap not exceeded (`config.application_limits`).
   - Row status is `queued` (not already `applied`).
4. Submit. Mechanism is platform-specific (form fill, API, easy-apply, etc.).
5. Capture confirmation (number, response, screenshot path if applicable).
6. Write application record: `database/applications/<job_id>.md`.
7. `tracking.update_row(id, { status: "applied", applied_date: now })`.

## Output

- New file: `database/applications/<job_id>.md`
- Log entry: `submit <job_id> → ok — confirmation=<conf>`

## Pre-Flight Failure

| Check Failed | Action |
|---|---|
| CV file missing | log `submit <id> → failed — no_cv`, do not change row status |
| Daily cap reached | log `submit <id> → skipped — cap`, leave row at `queued` |
| Row already applied | log `submit <id> → skipped — already_applied`, no change |

## Submission Failure

If the submission itself fails (form validation, network, etc.):
- Log `submit <id> → failed — <reason>`
- Leave row at `queued` (will retry next run)
- After 3 retries across runs, set `notes: "submit: failed 3x"` and the user can intervene

## Confirmation Required Mode

If `config.behavior.require_user_confirm_before_submit = true`, the orchestrator surfaces the queued list to the user and waits for explicit go-ahead before submit-agent runs.
