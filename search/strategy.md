# Search Strategy

What to search for. Read by `search-agent` to construct platform queries.

## Targeting

```yaml
roles:                          # Role keywords to search
  - "Software Engineer"
  - "Backend Engineer"
  - "Machine Learning Engineer"

seniority:                      # Maps to platform seniority filters
  - "Mid"
  - "Senior"

geographies:                    # Locations of interest
  - "San Francisco Bay Area"
  - "New York"
  - "Remote (US)"

industries: []                  # Empty = no industry filter

keywords_must:                  # Keywords required in title or JD
  - "Python"

keywords_nice:                  # Keywords that boost ranking but not required
  - "Distributed Systems"
  - "Kubernetes"
```

## Per-Platform Volume Budget

```yaml
volume:
  linkedin: 50                  # max new postings per run per platform
  indeed: 50
  glassdoor: 25
  ats-direct: 25
```

## Recency

```yaml
posted_within_days: 14          # ignore postings older than this
```

## Auto-Tuning

If consistent low fit scores from a particular query, search-agent should not auto-modify this file. The user adjusts the strategy manually based on the weekly review.
