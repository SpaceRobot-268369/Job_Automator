# Intake Rules

How the system handles partial rows users add manually to the tracking backend.

## The Lazy User Pattern

The user pastes a job URL into a Notion row (or appends a line to the CSV) and walks away. They expect the system to figure out the rest.

## Detection

`workflows/intake.md` calls `tracking.list_incomplete()` at the start of every run. A row is "incomplete" if:

- `url` is set, AND
- `status` is `discovered` (i.e. no agent has touched it yet), AND
- Any of these required-for-evaluation fields is empty:
  - `company`
  - `role`
  - `requirements_summary`
  - `job_type`
  - `remote`

## Handling

For each incomplete row:

1. **Mark in progress** — `update_row(id, { status: "discovered", notes: "intake: enriching" })` (status doesn't change yet; the note prevents re-entry if a parallel run starts).

2. **Enrich** — call `enrichment-agent` with the row's URL. The agent fetches the JD, extracts structured fields via `config/prompts/jd-extractor.md`, and writes them via `update_row`.

3. **Transition** — once all required fields are populated, status moves `discovered → enriched`.

4. **Evaluate** — `evaluator-agent` scores the row. If at or above threshold, status moves `enriched → evaluated → queued`. Otherwise `enriched → evaluated → skipped`.

5. **Log** — emit one log entry per row processed, summarizing what was filled and the resulting fit score.

## User-Provided Hints

If the user pre-filled some fields (e.g. they know the salary), enrichment must NOT overwrite them. Enrichment fills only fields that are currently empty.

## Bare Mention (No Backend Write)

If the user tells the agent in chat — "apply to this: <url>" — without writing to the tracking backend, the orchestrator first calls `create_row({ source: "user", url, status: "discovered" })` and then runs the same intake flow above.

## Failure Modes

- URL returns 404 / closed posting → `update_row(id, { status: "closed", notes: "intake: posting unavailable" })`.
- Enrichment can't extract a required field → leave row at `discovered`, log the failure, surface in the daily log so the user can fill manually.
