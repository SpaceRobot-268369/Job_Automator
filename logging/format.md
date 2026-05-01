# Log Entry Format

Every log entry has this shape regardless of backend:

```yaml
timestamp: 2026-05-01T14:32:11-07:00     # ISO 8601 with offset
level: info                               # debug | info | summary
agent: tracking-agent                     # which agent emitted it
action: update_row                        # short verb phrase
target: acme-eng-a1b2                     # id / url / "n/a"
outcome: ok                               # ok | skipped | failed
detail: "status: enriched → evaluated, fit_score: 8"
```

## Field Rules

- **timestamp**: ISO 8601 with timezone. Adapter fills if missing.
- **level**: required.
- **agent**: required. Use the bare name (no path), e.g. `search-agent`.
- **action**: required. snake_case verb, e.g. `discover_jobs`, `score_fit`, `submit`.
- **target**: optional. The thing acted on (a job id, a URL, a file path).
- **outcome**: required. `ok` | `skipped` | `failed`.
- **detail**: optional, ≤200 chars. Specific values that changed or the failure reason.

## Summary Entries

`level: summary` entries have a different shape — `detail` becomes a multi-line block:

```yaml
timestamp: 2026-05-01T22:00:00-07:00
level: summary
agent: orchestrator
action: daily_digest
outcome: ok
detail: |
  Today's run:
  - Searched 3 platforms → 47 new postings (12 dedup'd).
  - Enriched 12 user-dropped URLs.
  - Applied to 8 roles (standard mode).
  - Updated tracking for 19 rows.
  Notable: ghosted threshold reached for 4 applications from March.
```

This is the entry the user actually reads.

## Markdown Rendering (for the markdown adapter)

Each entry renders as:

```
- `2026-05-01T14:32:11-07:00` **[info]** tracking-agent `update_row` acme-eng-a1b2 → ok — status: enriched → evaluated, fit_score: 8
```

Summary entries render as a `## Summary` block with the multi-line detail beneath.
