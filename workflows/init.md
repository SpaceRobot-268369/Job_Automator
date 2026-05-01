# Workflow: Init

First-run onboarding. Run once when the system has no user data.

## Trigger

- User explicitly invokes init, OR
- Orchestrator detects empty `database/user-profile.md` on startup.

## Steps

1. **Orchestrator** detects empty database → invokes `init-agent`.
2. **init-agent** runs the conversation script (see `agents/init-agent.md`).
3. **init-agent** parses CV → writes `database/cv-structured.md`.
4. **init-agent** asks the user for their backend preferences (tracking, logging, email).
5. **init-agent** runs connector detection (see below) based on chosen backends.
6. **init-agent** updates `config/settings.md` with mode + backend choices.
7. **init-agent** initializes the tracking + logging backend files (empty table / log).
8. **init-agent** confirms with the user.
9. **Orchestrator** writes summary entry: "Init complete. Ready to run daily-search."

## Connector Detection (Step 5)

After the user chooses backends, `init-agent` reads `config/connectors.md` to determine which connectors are required, then checks each one:

```
For each required connector:
  → Attempt a lightweight no-op probe
  → If available: confirm with a checkmark
  → If missing:
      Surface the install instructions from config/connectors.md
      Offer three choices:
        a) "I'll install it now — re-run this step when done"
        b) "Skip and choose a different backend"
        c) "Continue anyway (some features will be disabled)"
      Wait for user choice before proceeding
```

Detection runs **after** backend selection so the user only sees prompts for connectors they actually need. A user who picks `csv` + `markdown` only sees the Playwright prompt.

### Minimal Viable Setup (No Installs)

If the user wants to skip all connectors for now:
- Fall back to `tracking.backend = markdown`, `logging.backend = markdown`
- Disable email
- Note in the summary that search + auto-submission are unavailable without Playwright

## Outputs

- `database/user-profile.md` populated
- `database/cv-structured.md` populated
- `cv/original/<filename>` saved
- `config/settings.md` updated (backends, mode, connector status)
- Tracking + logging backend files initialized
- One summary log entry listing which connectors are active and which are pending

## Idempotency

If run again with data present, init-agent asks which sections to refresh — never overwrites without confirmation.
