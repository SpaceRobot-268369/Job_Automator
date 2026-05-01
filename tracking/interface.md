# Tracking Interface

The contract every tracking adapter implements. Agents call only these operations — never an adapter directly. The active adapter is resolved from `config/settings.md → tracking.backend`.

## Operations

### `create_row(job)`
Insert a new position. Required fields per `tracking/schema.md`. Returns the assigned `id`.
- Must respect `behavior.dedup_by_url`: if URL already exists, return the existing id without creating a duplicate.

### `update_row(id, fields)`
Patch one or more fields on an existing row. Sets `last_updated` automatically. Idempotent.

### `find_by_url(url)`
Return the row whose `url` matches, or `null`.

### `find_by_id(id)`
Return the row, or `null`.

### `list_by_status(status)`
Return all rows with the given status. `status` must be a value from `tracking/status-enum.md`.

### `list_incomplete()`
Return rows that have a `url` but are missing one or more enrichment fields (company, role, requirements_summary, etc.). Used by `workflows/intake.md`.

### `enrich_row(id)`
Trigger `agents/enrichment-agent.md` against the row. Adapter is responsible for marking the row as in-progress so concurrent runs don't double-enrich.

## Field Source-of-Truth

Adapters must round-trip every field defined in `tracking/schema.md`. Backends with limited types (e.g. CSV) serialize complex fields (like `salary_range`) as JSON strings.

## Error Handling

- Network failures (Notion) → adapter raises; agents must log via `logging/` and abort the current row, not the whole workflow.
- Missing required field on `create_row` → adapter raises immediately.
- Status not in enum → adapter raises.

## Concurrency

The system runs single-agent. Adapters do not need to handle concurrent writers, but should still write atomically (e.g. write-temp-then-rename for file backends).
