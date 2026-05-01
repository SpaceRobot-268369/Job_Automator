# Platform: ATS Direct

Generic handler for postings hosted on company-owned ATS systems: Greenhouse, Lever, Workday, Ashby, etc. Used both as a discovery target (when configured per-company) and as the fallback submission path when other platforms redirect.

## Supported ATS

| ATS | URL Pattern | Form Style |
|---|---|---|
| Greenhouse | `boards.greenhouse.io/<company>/jobs/<id>` | Standard form |
| Lever | `jobs.lever.co/<company>/<id>` | Standard form |
| Ashby | `jobs.ashbyhq.com/<company>/<id>` | Standard form |
| Workday | `*.myworkdayjobs.com/...` | Multi-step, complex |

## Discovery

```yaml
companies_to_watch: []          # User-curated list of company ATS pages
                                # e.g. ["boards.greenhouse.io/anthropic"]
poll_interval_hours: 24
```

Each entry is a list-page URL. Search-agent fetches and extracts current postings.

## Submission

Each ATS has a different form schema. The agent:
1. Fetches the application form.
2. Maps fields to `database/user-profile.md` + structured CV values.
3. Uploads the tailored CV.
4. Submits.
5. Captures confirmation.

For Workday: multi-step. Each step's fields must be mapped; if any field requires unmapped info (e.g. "When were you authorized to work in country X?"), log `submit failed — unanswerable_question` and surface to user.

## Quirks

- Greenhouse and Lever expose stable APIs for postings in some cases. Prefer API over scraping when available.
- Custom employer questions (especially "Why do you want to work here?") are answered by a brief generation pass against the cover letter content. If the cover letter is disabled, log unanswerable.
