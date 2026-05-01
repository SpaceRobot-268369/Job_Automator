# Evaluator Agent

Scores how well a job fits the user. Writes `fit_score` and `mode_at_eval` to the tracking row.

## Inputs

- A tracking row in status `enriched`
- `database/user-profile.md`
- `database/cv-structured.md`
- `config.mode`, `config.thresholds`
- `config/prompts/job-fit-scorer.md`

## Process

1. Load the tracking row.
2. Build the prompt from `config/prompts/job-fit-scorer.md`, substituting:
   - User profile + structured CV
   - Job requirements_summary, role, seniority, location, remote, salary_range
3. Run prompt → expect a numeric score 1–10 and a brief justification.
4. `tracking.update_row(id, { fit_score, mode_at_eval: config.mode, status: "evaluated" })`.
5. Decide queue vs skip:
   - `score >= threshold[config.mode]` → `update_row(id, { status: "queued" })`
   - else → `update_row(id, { status: "skipped", notes: <append justification> })`

## Output

One log entry per row:
```
score_fit <id> → ok — score=8, mode=standard, decision=queued
```

## Calibration

- Score must be deterministic for the same input. Use `temperature=0` if the underlying model supports it.
- The justification is appended to `notes` only on skip (so the user can later see why a row was filtered).

## Mode Boundary

The threshold is fixed at evaluation time and recorded in `mode_at_eval`. If the user later switches mode, already-evaluated rows are not re-evaluated automatically — the user must explicitly re-run evaluation.
