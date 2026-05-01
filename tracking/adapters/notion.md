# Tracking Adapter: Notion (FUTURE)

Implements `tracking/interface.md` against a Notion database.

## Config

```yaml
tracking:
  backend: notion
  notion:
    database_id: ""           # The Notion database to use as the tracker
    integration_token: ""     # Or via env var NOTION_TOKEN
```

## Database Schema in Notion

The Notion database must have these properties (created during init by the user, or auto-provisioned):

| Schema Field | Notion Property Type |
|---|---|
| id | Title |
| source | Select (`auto`, `user`) |
| url | URL |
| company | Text |
| role | Text |
| job_type | Select |
| location | Text |
| remote | Select |
| salary_range | Text (JSON-encoded) |
| requirements_summary | Text |
| availability_required | Text |
| fit_score | Number |
| mode_at_eval | Select |
| status | Select (values from `tracking/status-enum.md`) |
| applied_date | Date |
| last_updated | Last edited time (Notion-managed) |
| notes | Text |

## Operation Mapping

| Interface Op | Notion API Call |
|---|---|
| `create_row` | `POST /v1/pages` with `parent.database_id` |
| `update_row` | `PATCH /v1/pages/<page_id>` |
| `find_by_url` | `POST /v1/databases/<id>/query` filtering by url |
| `find_by_id` | Stored mapping `id ↔ page_id` (cached in `tracking/data/notion-id-map.json`) |
| `list_by_status` | `query` with status filter |
| `list_incomplete` | `query` with status=`discovered` then post-filter for missing fields |

## User Workflow Advantage

This is the adapter the user benefits from most for the lazy-paste pattern. They open the Notion DB, create a new row, paste a URL into the URL property, and the next intake run picks it up.

## Rate Limits

Notion API: 3 requests/sec average. Adapter must throttle and retry with exponential backoff on 429s.

## Status

**Not yet implemented.** Stub adapter for future work. Until ready, `config.tracking.backend` must be `csv` or `markdown`.
