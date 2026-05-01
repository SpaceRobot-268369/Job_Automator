# Platform: LinkedIn

## Discovery

Query LinkedIn Jobs search via the public web interface (or LinkedIn API if access is granted).

```yaml
search_url_template: "https://www.linkedin.com/jobs/search/?keywords={keywords}&location={location}&f_TPR=r{seconds}"
auth: cookie                    # cookie | api | scraping_service
rate_limit_per_minute: 10
```

## Field Extraction From Listings

LinkedIn search results carry: title, company, location, posted_date, easy_apply_flag.
The job page itself carries: full JD, seniority level, employment type, salary (sometimes).

The search-agent populates as much as possible from the search results without fetching individual JD pages. The enrichment-agent fetches the JD page later if more detail is needed.

## Submission

```yaml
submission_modes:
  - easy_apply                  # In-platform 1-click; preferred
  - external_redirect           # Redirects to company ATS; handled by ats-direct
```

For `easy_apply`:
1. Fill required form fields from `database/user-profile.md`.
2. Upload tailored CV.
3. Submit.
4. Capture confirmation page text.

For `external_redirect`: hand off to `ats-direct.md` flow.

## Quirks

- Some postings have additional questionnaires. If a question is encountered that can't be answered from profile, log `submit failed — unanswerable_question` and surface to user.
- LinkedIn aggressively rate-limits scraping. Respect `rate_limit_per_minute`.
