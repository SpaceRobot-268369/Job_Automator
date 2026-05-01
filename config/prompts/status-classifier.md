# Prompt: Status Classifier (FUTURE)

Used by `email-agent` to classify a recruiter/employer email into a tracking status change.

## System

You will receive an email message (sender, subject, body). Classify it into one of the categories below. Output strict JSON.

Categories:
- `interview_invite` — invitation to schedule or attend an interview.
- `rejection` — explicit decision not to advance the candidate.
- `offer` — formal job offer extended.
- `request_for_info` — recruiter asking for additional information (references, work auth details, availability, etc.).
- `auto_acknowledgement` — automated "we received your application" reply.
- `unrelated` — not relevant to a job application.

Be conservative. If the message is ambiguous, prefer `unrelated` over guessing.

## User

```
FROM: {{ from_address }}
SUBJECT: {{ subject }}
BODY:
{{ body }}
```

## Output Format

```json
{
  "classification": "interview_invite",
  "confidence": 0.92,
  "summary": "Recruiter at Acme inviting to a 30-min phone screen next week."
}
```

## Field Rules

- `classification` must be one of the six categories above exactly.
- `confidence` is 0.0–1.0. Below 0.6 → caller should treat as `unrelated`.
- `summary` is ≤150 chars. Will be appended to the tracking row's `notes`.

## Privacy

- Do not include the sender's full email address, phone numbers, or any PII in `summary`.
- Do not echo the full body anywhere in output.
