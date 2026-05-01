# Logging Adapter: Notion (FUTURE)

Implements `logging/interface.md` against a Notion page or database.

## Config

```yaml
logging:
  backend: notion
  notion:
    page_id: ""               # A Notion page that will host log content
    integration_token: ""     # Or via env var NOTION_TOKEN
```

## Layout in Notion

Two options, chosen by the user during init:

### Option A: One Page Per Day (default)

Under the configured parent page, create child pages titled `YYYY-MM-DD`. Each child contains:
- A toggle block "Entries" with bulleted list of all `info`/`debug` entries.
- A callout block "Summary" with the daily digest.

### Option B: Database

Create a Notion database with columns matching `logging/format.md` fields. Each entry is a row.

## Operation Mapping

| Interface Op | Notion API |
|---|---|
| `append_entry` | `PATCH /v1/blocks/<today_page>/children` add a bulleted-list block |
| `append_summary` | Update or insert the callout block |
| `get_today` | `GET /v1/blocks/<today_page>/children` |
| `get_range` | List child pages by date title, fetch each |
| `rotate` | Move pages older than retention to an "Archive" subpage |

## Status

**Not yet implemented.** Stub adapter for future work. Until ready, `config.logging.backend` must be `markdown` or `csv`.
