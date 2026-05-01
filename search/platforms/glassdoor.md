# Platform: Glassdoor

## Discovery

```yaml
search_url_template: "https://www.glassdoor.com/Job/jobs.htm?sc.keyword={keywords}&locKeyword={location}"
auth: cookie                    # account often required
rate_limit_per_minute: 10
```

## Field Extraction

Search results: title, company, location, salary_estimate (Glassdoor's own estimate, not the posting's), rating.
Job page: full JD, employer reviews link.

`salary_estimate` is NOT written to `salary_range` (which is for posting-stated salary). Store under `notes` if useful.

## Submission

Glassdoor does not host applications natively. Every "apply" redirects to:
- The company's ATS, OR
- LinkedIn / Indeed.

So this platform is discovery-only. Submission is delegated to `ats-direct.md` or the redirect target.

## Quirks

- Login wall on many JD pages. Maintain a session cookie.
- Reviews/rating data is NOT used by the evaluator (avoid bias). It's stored only as raw context.
