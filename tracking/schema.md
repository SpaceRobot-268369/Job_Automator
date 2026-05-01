# Tracking Schema

Every row in the tracking table represents one job position. Backend-agnostic — adapters map these fields to their native storage.

## Columns

| Field | Type | Required | Notes |
|---|---|---|---|
| id | string | yes | Slug: `<company>-<role>-<hash>` |
| source | enum | yes | `auto` (search agent) \| `user` (manually added) |
| url | string | yes | Canonical job posting URL |
| company | string | no* | Filled by enrichment if missing |
| role | string | no* | Filled by enrichment if missing |
| job_type | enum | no* | `full_time` \| `part_time` \| `contract` \| `internship` |
| location | string | no* | |
| remote | enum | no* | `remote` \| `hybrid` \| `onsite` |
| salary_range | object | no | `{ min, max, currency, period }` |
| requirements_summary | string | no* | Short bulleted summary of JD requirements |
| availability_required | string | no | e.g. "Immediate", "2026-Q3" |
| fit_score | number | no | 1–10, set by evaluator-agent |
| mode_at_eval | enum | no | `standard` \| `desperate` (mode at score time) |
| status | enum | yes | See `tracking/status-enum.md`. Default: `discovered` |
| applied_date | datetime | no | Set by submit-agent |
| last_updated | datetime | yes | Set automatically on every write |
| notes | string | no | Freeform |

`*` = required for evaluation, but may be empty when row is first created (e.g. user-dropped URL). Intake workflow fills these in.

## Lifecycle

```
discovered → enriched → evaluated → queued → applied → <outcome>
```

Outcomes: `interview`, `offer`, `rejected`, `ghosted`, `withdrawn`. See `status-enum.md`.

## Indexing

Adapters should support efficient lookup by:
- `url` (for dedup)
- `status` (for queue processing)
- `id` (for direct access)

For file-based adapters, full-table scan is acceptable up to ~10k rows.
