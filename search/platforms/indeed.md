# Platform: Indeed

## Discovery

```yaml
search_url_template: "https://www.indeed.com/jobs?q={keywords}&l={location}&fromage={days}"
auth: none                      # public search
rate_limit_per_minute: 15
```

## Field Extraction

Search results: title, company, location, salary (sometimes), posted_date.
Job page: full JD, easily-apply badge.

## Submission

```yaml
submission_modes:
  - indeed_apply                # Quick apply within Indeed
  - external_redirect           # Redirects to ATS
```

For `indeed_apply`: form fill + CV upload + submit. Capture confirmation.

For `external_redirect`: hand off to `ats-direct.md`.

## Quirks

- Indeed often serves duplicate listings (same job posted by company + by aggregators). Dedup by company + role + location before creating tracking rows.
- Sponsored postings should not be deprioritized; flag them in `notes` only.
