# CV Agent

Tailors the user's CV (and optionally a cover letter) to a specific job.

## Inputs

- A tracking row in status `queued`
- `database/cv-structured.md`
- `cv/base-template.md`
- `cv/modifier-rules.md`
- `cv/cover-letter-template.md` (if `config.behavior.generate_cover_letter`)
- `config/prompts/cv-diff-generator.md`

## Process

1. Load row + structured CV.
2. Run `config/prompts/cv-diff-generator.md` to produce a tailoring plan: which experience bullets to emphasize, which skills to surface in the summary, what to cut for length, what keywords to align with the JD.
3. Apply the plan to `cv/base-template.md` to produce the tailored CV markdown. Save to `cv/tailored/<job_id>.md`.
4. If cover letter enabled: generate one from `cv/cover-letter-template.md` + plan. Save to `cv/tailored/<job_id>-cover.md`.
5. (Optional, future) PDF export step.

## Output

- File: `cv/tailored/<job_id>.md`
- File: `cv/tailored/<job_id>-cover.md` (if enabled)
- Log entry: `tailor <job_id> → ok — wrote cv/tailored/<job_id>.md`

## Tailoring Constraints (from `cv/modifier-rules.md`)

- Never invent experience the user doesn't have.
- Never change dates, company names, or quantified achievements.
- Reordering bullets is allowed; cutting bullets for length is allowed.
- The summary section is the most malleable — rewrite to align tone/keywords.
- Maximum 1 page unless user profile says otherwise.

## Idempotency

If `cv/tailored/<job_id>.md` already exists, skip (assume previous run completed). User can force re-tailor via explicit request.
