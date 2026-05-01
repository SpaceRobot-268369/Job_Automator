# Job Automator

An AI-driven system that automates the end-to-end job search workflow:
discover → evaluate → tailor CV → submit → track → log.

## Operating Principles

1. **Agents are stateless.** All persistent state lives in `database/`, `tracking/` (via adapter), and `logging/` (via adapter). No agent holds long-term memory between runs.

2. **Adapters, not platforms.** Tracking and logging never call Notion, CSV, or any backend directly. They go through `tracking/interface.md` and `logging/interface.md`. The active backend is resolved from `config/settings.md`.

3. **Tracking ≠ Logging.**
   - **Tracking** = a table of job positions and their status. Machine-maintained, queried by agents.
   - **Logging** = an append-only narrative of agent actions. Human-readable, the user's daily digest.

4. **Two job sources, one pipeline.** Auto-discovered jobs (from `search/`) and user-dropped links (detected by `tracking/intake-rules.md`) feed into the same evaluate → apply pipeline.

5. **Mode-driven thresholds.** `standard` mode applies only to high-fit roles; `desperate` mode lowers the bar. Every evaluation records `mode_at_eval` so decisions are auditable.

## Directory Map

| Folder | Purpose |
|---|---|
| `agents/` | AI agent definitions (prompt + behavior spec, one per agent) |
| `database/` | User profile, parsed CV, application records — system source of truth |
| `search/` | Job discovery: strategy, filters, per-platform configs, raw results |
| `cv/` | Original CV, base template, tailoring rules, per-application outputs |
| `tracking/` | Position status table — interface + schema + adapters |
| `logging/` | Agent activity log — interface + format + adapters |
| `workflows/` | End-to-end orchestration scripts |
| `config/` | Global settings + shared prompt fragments |

## Read Order for New Contributors

1. `config/settings.md` — what knobs exist
2. `database/schema.md` — what we know about the user
3. `tracking/schema.md` + `tracking/interface.md` — how positions are tracked
4. `agents/orchestrator.md` — how it all composes
5. `workflows/` — concrete end-to-end flows

## Conventions

- Files prefixed with `_` (e.g. `_template.md`) are templates, not data.
- Status values are canonical: see `tracking/status-enum.md`.
- All timestamps are ISO 8601 with timezone.
- Currency in tracking/database is stored as a normalized object: `{ amount, currency, period }`.

## Future Components (stubbed, not yet active)

- `agents/email-agent.md` + `workflows/email-check.md` — inbox-driven status updates.
- `tracking/adapters/notion.md` + `logging/adapters/notion.md` — Notion backend.
