# Database Schema

Defines the persistent entities the system reads and writes. The "database" is a folder of structured MD files — no real DB engine. Each file's frontmatter holds the canonical fields; freeform content below is supplementary.

## Entities

### User
File: `database/user-profile.md`
The human operator. One per system.

| Field | Type | Notes |
|---|---|---|
| name | string | Full legal name |
| email | string | Primary contact |
| phone | string | Optional |
| location | string | Current city / country |
| willing_to_relocate | bool | |
| visa_status | string | e.g. "US Citizen", "H1B sponsorship required" |
| target_roles | list<string> | e.g. ["Software Engineer", "ML Engineer"] |
| target_seniority | string | e.g. "Mid", "Senior", "Staff" |
| target_industries | list<string> | |
| salary_floor | object | `{ amount, currency, period }` |
| remote_preference | enum | `remote_only` \| `hybrid` \| `onsite` \| `any` |
| languages | list<string> | Spoken languages |
| portfolio_url | string | |
| linkedin_url | string | |
| github_url | string | |
| created_at | datetime | |
| updated_at | datetime | |

### CV (Structured)
File: `database/cv-structured.md`
The parsed form of the user's CV. Used as input to `cv-agent`.

| Field | Type | Notes |
|---|---|---|
| summary | string | Professional summary / objective |
| skills | list<string> | Flat skill list |
| skill_categories | map<string, list<string>> | Optional grouping |
| experience | list<Experience> | See below |
| education | list<Education> | |
| certifications | list<Certification> | |
| projects | list<Project> | |
| publications | list<string> | |
| awards | list<string> | |

`Experience`: `{ company, role, start_date, end_date, location, bullets[] }`
`Education`: `{ institution, degree, field, start_date, end_date, gpa? }`
`Certification`: `{ name, issuer, date, expires? }`
`Project`: `{ name, description, technologies[], url? }`

### Application
File: `database/applications/<job-id>.md`
One file per submitted application. Linked to a tracking row via `job_id`.

| Field | Type | Notes |
|---|---|---|
| job_id | string | Matches tracking row id |
| submitted_at | datetime | |
| cv_path | string | Path under `cv/tailored/` |
| cover_letter_path | string | Optional |
| platform | string | Where it was submitted |
| confirmation | string | Confirmation number / response |
| fit_score | number | 1–10 |
| mode_at_eval | enum | `standard` \| `desperate` |
| notes | string | |

## Conventions

- IDs are slugs: `<company>-<role>-<short-hash>` (e.g. `acme-senior-eng-a1b2c3`).
- All datetimes are ISO 8601 with timezone offset.
- Empty optional fields are omitted, not set to `null`.
