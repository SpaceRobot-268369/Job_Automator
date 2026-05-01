# Cover Letter Template

Used by `cv-agent` when `config.behavior.generate_cover_letter = true`.

## Structure

```
{{ date }}

{{ recruiter_or_hiring_manager_name_if_known }}
{{ company }}

Dear {{ recipient }},

[Paragraph 1: Opening — 2 sentences.
 - State the role being applied for and where it was found.
 - One sentence on why this company specifically (cite something concrete from the JD or company, not generic).]

[Paragraph 2: Fit — 4–6 sentences.
 - Reference 1–2 specific accomplishments from the structured CV that match the top JD requirements.
 - Use the JD's vocabulary.
 - Quantify wherever possible.]

[Paragraph 3: Close — 2 sentences.
 - Express interest in discussing further.
 - Thank them for considering the application.]

Sincerely,
{{ user.name }}
```

## Constraints

- ≤300 words total.
- No filler ("I am writing to express my interest in...").
- No fabricated company knowledge.
- No flattery ("your incredible team").
- Match the formality level of the JD (startup casual vs. enterprise formal).

## Output

Saved to `cv/tailored/<job_id>-cover.md` alongside the tailored CV.
