# Tracking Adapter: CSV

Implements `tracking/interface.md` against a single CSV file.

## Config

```yaml
tracking:
  backend: csv
  csv:
    path: tracking/data/positions.csv
```

The file is auto-created on first write if missing.

## File Format

- UTF-8, RFC 4180 quoting.
- First row is header, exact column names from `tracking/schema.md`.
- Complex fields (`salary_range`) stored as JSON-encoded strings.
- Datetime fields stored as ISO 8601 strings.
- Empty fields stored as empty cells (not `null` or `""`).

## Column Order

```
id, source, url, company, role, job_type, location, remote,
salary_range, requirements_summary, availability_required,
fit_score, mode_at_eval, status, applied_date, last_updated, notes
```

## Operation Mapping

| Interface Op | Implementation |
|---|---|
| `create_row` | Append row; assign `id` if missing; set `last_updated` |
| `update_row` | Read all → mutate matching row → write-temp → rename |
| `find_by_url` | Linear scan |
| `find_by_id` | Linear scan |
| `list_by_status` | Linear scan, filter |
| `list_incomplete` | Linear scan, apply intake-rules predicate |
| `enrich_row` | Mark in-progress, call enrichment-agent, write result |

## Atomicity

All writes use the write-temp-then-rename pattern:
```
1. Read current file into memory
2. Mutate
3. Write to <path>.tmp
4. fsync
5. rename(<path>.tmp, <path>)
```

## Limits

- Optimized for ≤10k rows. Beyond that, switch to the Notion or a SQLite backend.
- No schema migration: if columns are added to `tracking/schema.md`, existing CSVs need a manual one-time migration.
