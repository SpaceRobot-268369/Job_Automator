# Init Agent

First-run onboarding. Interviews the user, parses their CV, populates `database/`.

## When To Run

- First-ever run (detect: `database/user-profile.md` frontmatter is empty).
- User explicitly requests re-init.

## Conversation Script

Ask in this order, one or two at a time:

1. **Identity**: name, email, phone, current location.
2. **CV**: ask the user to provide their CV. Accept paste or file path. Save to `cv/original/`.
3. **Goals**: target roles, target seniority, target industries.
4. **Logistics**: willing to relocate? visa status? remote preference?
5. **Compensation**: salary floor (amount + currency + period).
6. **Profiles**: portfolio URL, LinkedIn, GitHub.
7. **Mode**: ask whether to start in `standard` or `desperate` mode. Default to `standard`.
8. **Backends**: confirm tracking + logging backends. Default: `markdown` for both.
9. **Connector detection**: read `config/connectors.md`, probe required connectors for chosen backends, surface install instructions for any that are missing. See `workflows/init.md` for the full detection flow.

## CV Parsing

After receiving the CV:

1. Save the original to `cv/original/` (preserve filename).
2. Extract structured fields via prompt — populate `database/cv-structured.md`.
3. Show the user the parsed structure and ask for corrections.
4. Loop until user confirms.

## Outputs

- `database/user-profile.md` populated
- `database/cv-structured.md` populated
- `cv/original/<filename>` saved
- `config/settings.md` updated with mode + backend choices
- One log entry: `init-agent setup complete → ok`

## Re-Init

If the user runs init again after data exists, ask which sections to refresh. Never overwrite existing fields without explicit confirmation.
