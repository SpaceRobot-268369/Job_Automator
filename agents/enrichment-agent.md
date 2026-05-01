# Enrichment Agent

Given a tracking row that has a URL but missing fields, fetches the JD and fills the rest.

## Inputs

- A tracking row id in status `discovered`
- `config/prompts/jd-extractor.md`

## Process

1. Load the row. Verify `url` is set.
2. Fetch the JD page content. Strip nav/footer/boilerplate.
3. Run `config/prompts/jd-extractor.md` against the cleaned content. Expect structured output:
   - `company`, `role`, `job_type`, `location`, `remote`, `salary_range` (if disclosed), `requirements_summary`, `availability_required`
4. For each extracted field, only write if the row's existing value is empty (do not overwrite user-provided hints).
5. `tracking.update_row(id, { ...filled, status: "enriched" })`.

## Output

One log entry:
```
enrich <id> → ok — filled: [company, role, requirements_summary, ...]
```

## Failure Modes

| Cause | Handling |
|---|---|
| URL 404 / closed | `update_row(id, { status: "closed", notes: "enrich: posting unavailable" })` |
| Cloudflare / bot block | log `enrich <id> → failed — blocked`, leave row at `discovered` |
| Extracted fields incomplete (missing required) | log warning, leave row at `discovered`, surface in daily summary |

## Source-of-Truth Rule

Enrichment never overwrites a non-empty field. This protects:
- User hints (e.g. user typed in salary themselves)
- Search-agent-provided fields (which may be more authoritative than the JD page)
