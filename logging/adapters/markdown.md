# Logging Adapter: Markdown

Implements `logging/interface.md` against daily Markdown files.

## Config

```yaml
logging:
  backend: markdown
  markdown:
    directory: logging/logs/
```

## File Layout

One file per day: `logging/logs/YYYY-MM-DD.md`.

```markdown
# Log — 2026-05-01

## Entries

- `2026-05-01T09:02:11-07:00` **[info]** search-agent `discover_jobs` linkedin → ok — 18 new
- `2026-05-01T09:03:44-07:00` **[info]** evaluator-agent `score_fit` acme-eng-a1b2 → ok — 8/10
- `2026-05-01T09:04:01-07:00` **[info]** cv-agent `tailor` acme-eng-a1b2 → ok — wrote cv/tailored/acme-eng-a1b2.md
- `2026-05-01T09:04:55-07:00` **[info]** submit-agent `submit` acme-eng-a1b2 → ok — confirmation #ABC123

## Summary

> 2026-05-01T22:00:00-07:00 — orchestrator
>
> Searched 3 platforms → 47 new postings.
> Enriched 12 user-dropped URLs.
> Applied to 8 (daily cap reached).
> Tracking updated for 19 rows.
```

## Operation Mapping

| Interface Op | Implementation |
|---|---|
| `append_entry` | Open today's file, append a line under `## Entries`, fsync |
| `append_summary` | Replace `## Summary` block (or append if missing) |
| `get_today` | Parse today's file |
| `get_range` | Iterate files in date range, parse each |
| `rotate` | Move files older than `retention_days` to `logging/logs/archive/` |

## Atomicity

Append-only writes use `O_APPEND` semantics; rewrite operations (replacing the summary block) use write-temp-then-rename.

## Why Markdown?

This is the default and recommended backend. Daily files are easy for the user to open, scroll, and search. The summary block at the bottom is what they actually read.
