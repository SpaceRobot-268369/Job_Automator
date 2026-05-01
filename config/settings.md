# Global Settings

The single source of truth for runtime configuration. Agents read this file at the start of every workflow.

## Operating Mode

```yaml
mode: standard                # standard | desperate
```

- `standard`: apply only to roles meeting the high fit threshold; respect daily caps strictly.
- `desperate`: lower the bar; apply to more roles per day. Used when actively job-hunting on a deadline.

## Fit Thresholds

Scores are 1–10, produced by `config/prompts/job-fit-scorer.md`.

```yaml
thresholds:
  standard: 7                 # minimum fit score to apply
  desperate: 4
```

## Application Limits

```yaml
application_limits:
  daily_max_standard: 10
  daily_max_desperate: 25
  weekly_max: 80              # hard ceiling regardless of mode
```

## Search Platforms

```yaml
platforms_enabled:
  - linkedin
  - indeed
  - glassdoor
  - ats-direct
```

Each entry maps to a config file under `search/platforms/`.

## Tracking Backend

```yaml
tracking:
  backend: csv                # csv | markdown | notion
  csv:
    path: tracking/data/positions.csv
  markdown:
    path: tracking/data/TRACKING.md
  notion:
    database_id: ""           # populated by user during init
```

## Logging Backend

```yaml
logging:
  backend: markdown           # markdown | csv | notion
  verbosity: info             # debug | info | summary
  retention_days: 90
  markdown:
    directory: logging/logs/
  csv:
    path: logging/logs/log.csv
  notion:
    page_id: ""
```

## Email (Future)

```yaml
email:
  enabled: false
  provider: gmail             # gmail | outlook | imap
  check_interval_hours: 6
  inbox_label: "Job Applications"
```

## Behavior Flags

```yaml
behavior:
  dedup_by_url: true          # skip jobs whose URL already exists in tracking
  auto_enrich_user_links: true
  require_user_confirm_before_submit: false
  generate_cover_letter: true
```
