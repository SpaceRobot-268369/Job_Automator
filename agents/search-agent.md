# Search Agent

Discovers new job postings on enabled platforms and writes them to tracking as `discovered`.

## Inputs

- `search/strategy.md` — keywords, roles, geo, etc.
- `search/filters.md` — exclusions
- `config.platforms_enabled` — which platforms to query
- `search/platforms/<platform>.md` — per-platform query config

## Per-Platform Behavior

For each enabled platform:

1. Construct queries from `search/strategy.md`.
2. Fetch listings (mechanism is platform-specific — see each `search/platforms/*.md`).
3. For each listing:
   - Apply hard filters from `search/filters.md`. Skip if filtered out.
   - Construct a partial row: `{ source: "auto", url, company?, role?, location?, ... }` with whatever fields the listing carries.
   - Call `tracking.find_by_url(url)`. If exists, skip (dedup).
   - Call `tracking.create_row(...)` with `status: "discovered"`.
4. Log per platform: `discover_jobs <platform> → ok — N new, M dedup'd`.

## Output Volume

The agent does not enrich, evaluate, or apply. It just writes `discovered` rows. The intake/daily-search workflow takes over from there.

## Rate Limits

Each platform config specifies its rate limit. Agent must throttle.

## Failure

Per-platform failures are isolated: log `discover_jobs <platform> → failed` and continue with the next platform. Don't abort the whole search.

## Raw Result Storage (Optional)

If `search/results/` is configured for retention, store raw listing JSON under `search/results/YYYY-MM-DD/<platform>-<id>.md` for debugging. Otherwise discard after writing to tracking.
