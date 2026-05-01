# Logging Interface

The contract every logging adapter implements. Agents call only these operations. Active adapter resolved from `config/settings.md → logging.backend`.

## Operations

### `append_entry(entry)`
Append a single log entry. Entry shape per `logging/format.md`. Adapter assigns timestamp if missing.

### `append_summary(summary)`
Append a free-text summary block at the end of a workflow run. Used by orchestrator for the daily digest.

### `get_today()`
Return all entries from today (midnight local time → now), in chronological order. Used by orchestrator to compose the daily summary.

### `get_range(start, end)`
Return entries in `[start, end)`. Used by `workflows/weekly-review.md`.

### `rotate()`
Apply the retention policy: delete or archive entries older than `config.logging.retention_days`.

## Verbosity

Each entry has a level: `debug` | `info` | `summary`.
The adapter writes only entries at or above `config.logging.verbosity`.

- `debug`: every adapter call, every prompt issued.
- `info`: every meaningful agent action (search complete, row enriched, application submitted).
- `summary`: only end-of-workflow narrative blocks.

## What Gets Logged

Every workflow MUST end with one `summary` entry written by the orchestrator. This is the user's daily digest. Examples:

```
Searched 3 platforms → 47 new postings.
Enriched 12 user-dropped URLs.
Evaluated 59 → 11 above threshold (standard mode, ≥7).
Applied to 8 (daily cap reached). 3 rolled over to tomorrow.
Tracking updated for 19 rows.
```

## What Does NOT Get Logged

- Full CV content
- Full email bodies
- Auth tokens, API keys, credentials of any kind

## Atomicity

Every `append_entry` is durable before returning (fsync for file backends, awaited API call for network backends).
