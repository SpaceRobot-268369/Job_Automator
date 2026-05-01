# Logging Config

This file documents the logging-related fields in `config/settings.md`. The actual values live there, not here.

## Active Settings (read from `config/settings.md`)

```yaml
logging:
  backend: markdown           # markdown | csv | notion
  verbosity: info             # debug | info | summary
  retention_days: 90
```

## Verbosity Decision Guide

| Verbosity | Use When |
|---|---|
| `debug` | Diagnosing why an agent misbehaved; expect 100s of entries per run |
| `info` | Default — meaningful actions, ~10–50 entries per run |
| `summary` | Production / daily-use mode where the user only wants the digest |

The user can change verbosity per-run by passing it to the orchestrator; this overrides the config for that run only.

## Rotation

The orchestrator calls `rotate()` once per day, before the daily summary entry is written. Entries older than `retention_days` are deleted (file backends) or archived to a `logging/logs/archive/` subfolder.

## What the User Reads

The user is expected to read **only** the `summary` entries. The `info` and `debug` entries exist for agent debugging and audit, not human consumption.

The orchestrator's last action in any workflow is to call `append_summary` with a plain-English narrative — that's the entry the user sees first.
