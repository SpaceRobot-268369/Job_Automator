# Sync Rules

When and how agents write to the tracking table.

## Creation

A row is created in exactly two situations:

1. **Auto-discovered**: `search-agent` finds a new posting → calls `create_row({ source: "auto", url, status: "discovered", ... })`. Other fields populated if available from the search result.

2. **User-dropped**: User adds a row to the tracking backend manually (just a URL, or URL + a few fields). The intake workflow detects this — see `tracking/intake-rules.md`.

Before creating, the adapter checks `find_by_url(url)`. If a row exists, return that id; do not create a duplicate.

## Updates

Only the responsible agent writes to a given field:

| Field | Writer |
|---|---|
| `company`, `role`, `job_type`, `location`, `remote`, `salary_range`, `requirements_summary`, `availability_required` | `enrichment-agent` |
| `fit_score`, `mode_at_eval` | `evaluator-agent` |
| `status` (→ `applied`), `applied_date` | `submit-agent` |
| `status` (→ `interview` / `rejected` / `offer` / etc.) | `email-agent` (future) or user manual |
| `notes` | any agent (append-only; never overwrite) |
| `last_updated` | adapter (automatic) |

## Status Transitions

Every status write must respect the transition graph in `tracking/status-enum.md`. Violations raise an error and are logged.

## Atomicity

For file backends: every write goes through write-temp-then-rename so partial writes never corrupt the file.
For Notion: a single API call per `update_row`.

## Logging Side Effect

Every successful write to tracking emits one log entry via `logging/interface.md`:

```
<timestamp> tracking-agent update_row id=<id> fields=<changed_fields>
```

This is what gives the user a daily narrative of what happened — they read the log, not the table.
