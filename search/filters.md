# Search Filters

Hard exclusions applied during discovery, before a row is even created in tracking.

## Exclusions

```yaml
companies_blocklist: []         # Never apply to these companies
                                # e.g. ["Acme Corp"] — past bad experience

domains_blocklist: []           # Skip postings on these domains
                                # e.g. ["spam-jobs.com"]

title_excludes:                 # Skip if title contains any of these (case-insensitive)
  - "Internship"                # if user is not a student
  - "Unpaid"

salary_floor_strict: false      # If true, skip postings with salary < user.salary_floor
                                # If false (default), let evaluator score it down

require_remote: false           # If true, skip non-remote
visa_must_sponsor: false        # If true, skip if posting says "no sponsorship"
```

## Application Rules

Filters apply BEFORE evaluation. Their job is to cut obvious noise so the evaluator only spends tokens on plausible matches.

A filtered-out posting is NOT written to tracking — it's invisible to the user. If the user wants to see what was filtered, set `config.behavior.log_filtered_postings = true` (debug-level only).
