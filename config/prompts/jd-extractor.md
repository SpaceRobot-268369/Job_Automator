# Prompt: JD Extractor

Used by `enrichment-agent` to extract structured fields from raw job description content.

## System

You will receive raw text scraped from a job posting page. Extract structured fields per the schema below. Output strict JSON.

If a field is genuinely absent from the posting, set it to `null` — do not guess.

## User

```
RAW JOB POSTING:
{{ raw_text }}

URL: {{ url }}
```

## Output Format

```json
{
  "company": "Acme Corp",
  "role": "Senior Software Engineer",
  "job_type": "full_time",
  "location": "San Francisco, CA",
  "remote": "hybrid",
  "salary_range": {
    "min": 180000,
    "max": 240000,
    "currency": "USD",
    "period": "year"
  },
  "requirements_summary": "5+ years backend; Python/Go; distributed systems; AWS; mentorship of junior engineers.",
  "availability_required": "Immediate"
}
```

## Field Rules

- `job_type` ∈ {`full_time`, `part_time`, `contract`, `internship`}.
- `remote` ∈ {`remote`, `hybrid`, `onsite`}. If unstated, default to `onsite`.
- `salary_range` is `null` if not disclosed.
- `requirements_summary` is a SINGLE sentence (or short bulleted line) ≤300 chars summarizing the must-haves. Do not list every nice-to-have.
- `availability_required` is `null` unless the posting specifies a start window.

## Robustness

- Strip HTML/markdown formatting before reasoning.
- If multiple roles appear in one page, extract the one matching `url` fragment (e.g. `#senior-eng`) or the first listed.
- Never fabricate a company name from URL alone — if not visible in the text, set `company: null`.
