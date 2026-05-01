# Tracking Adapter: Markdown

Implements `tracking/interface.md` against a single Markdown file containing a GitHub-flavored table.

## Config

```yaml
tracking:
  backend: markdown
  markdown:
    path: tracking/data/TRACKING.md
```

## File Format

```markdown
# Job Tracking

<!-- Managed by Job Automator. Manual edits to URL or notes columns are preserved; do not edit other columns by hand. -->

| id | source | url | company | role | job_type | location | remote | salary_range | requirements_summary | availability_required | fit_score | mode_at_eval | status | applied_date | last_updated | notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| acme-eng-a1b2 | auto | https://... | Acme | Senior Engineer | full_time | NYC | hybrid | {"min":150000,...} | "..." | Immediate | 8 | standard | applied | 2026-05-01T... | 2026-05-01T... | |
```

- Pipe-escaped: `|` in any cell becomes `\|`.
- Multi-line cells: newlines become `<br>`.
- Empty cells are a single space.

## Operation Mapping

Same as the CSV adapter — read-mutate-write whole file. Use a streaming MD table parser.

## User-Friendly Behavior

This adapter is the recommended one for users who want to occasionally hand-edit the table (e.g. paste a URL into a new row).

- A row with only `url` filled in is recognized as user-dropped (intake will pick it up).
- The header comment warns users not to edit machine-managed columns.

## Atomicity

Same write-temp-then-rename pattern as CSV.

## Limits

- Up to ~5k rows comfortably. MD tables get unwieldy past that.
