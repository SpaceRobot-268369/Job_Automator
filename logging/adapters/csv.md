# Logging Adapter: CSV

Implements `logging/interface.md` against a single CSV file.

## Config

```yaml
logging:
  backend: csv
  csv:
    path: logging/logs/log.csv
```

## File Format

```
timestamp,level,agent,action,target,outcome,detail
2026-05-01T09:02:11-07:00,info,search-agent,discover_jobs,linkedin,ok,18 new
```

- UTF-8, RFC 4180 quoting.
- Multi-line `detail` (e.g. summary entries) is quoted and contains literal `\n`.
- Header row written on file creation.

## Operation Mapping

| Interface Op | Implementation |
|---|---|
| `append_entry` | Append row to file (O_APPEND, fsync) |
| `append_summary` | Append a row with `level=summary` and multi-line `detail` |
| `get_today` | Stream-scan, filter by `timestamp >= today_midnight` |
| `get_range` | Stream-scan, filter by range |
| `rotate` | Read file, drop rows older than retention, write-temp-rename |

## Trade-offs

- Better for analysis (load into pandas, etc.) than for daily reading.
- Worse than markdown for human consumption — choose this if you plan to chart/aggregate logs.
