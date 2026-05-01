# CV Modifier Rules

Constraints `cv-agent` must respect when tailoring.

## Hard Rules (Never Violate)

1. **Truth**: never invent experience, skills, projects, dates, or quantified achievements.
2. **Identity-fixed fields**: never change company names, role titles held, dates, degrees earned, institution names.
3. **Quantified results**: numbers ("reduced latency 40%", "managed team of 6") are reproduced verbatim. Don't round, don't reinterpret.
4. **Length**: max 1 page unless `database/user-profile.md` says otherwise. Senior/staff candidates may use 2 pages.

## Soft Rules (Prefer)

1. **Reorder before cutting**: experience bullets are reordered to put role-relevant items first; cuts happen only if length demands it.
2. **Summary is malleable**: the summary section is rewritten freely to align tone and surface the most relevant 3–4 themes.
3. **Skill ordering**: skills the JD calls out are listed first.
4. **Keyword alignment**: prefer the JD's terminology when the user's CV uses synonyms (e.g. JD says "K8s" → use "K8s" not "Kubernetes").

## Cover Letter Tailoring

Cover letters are generated, not edited:
1. Use `cv/cover-letter-template.md` structure.
2. Reference 1–2 specific bullets from the structured CV that match JD requirements.
3. Address the company by name; do not use "Dear Hiring Manager" if a recruiter name is in the JD.
4. ≤300 words.

## What To Cut First (When Over Length)

In order:
1. Old experience (>10 years ago) — collapse into a one-liner.
2. Project entries unrelated to the role.
3. Skill entries not in the JD or adjacent to it.
4. Verbose education detail.

Never cut:
- Most recent role's bullets.
- Quantified achievements directly relevant to JD.
