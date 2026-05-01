# Status Enum

Canonical values for `tracking.status`. Adapters must reject any value not on this list.

## Pre-application

| Value | Meaning |
|---|---|
| `discovered` | Found by search-agent or dropped by user; not yet enriched |
| `enriched` | All schema fields populated; awaiting evaluation |
| `evaluated` | Fit score set; awaiting queue decision |
| `queued` | Above threshold; ready for apply workflow |
| `skipped` | Below threshold or filtered out; will not apply |

## Active

| Value | Meaning |
|---|---|
| `applied` | Submission confirmed |
| `interview` | At least one interview scheduled or completed |
| `offer` | Offer received |

## Terminal

| Value | Meaning |
|---|---|
| `rejected` | Explicit rejection received |
| `ghosted` | No response after configured threshold (default: 30 days) |
| `withdrawn` | User withdrew application |
| `accepted` | User accepted an offer (game over for that row) |
| `closed` | Posting closed before submission completed |

## Transitions

Allowed transitions (enforced by `tracking/sync-rules.md`):

```
discovered  → enriched | skipped | closed
enriched    → evaluated | skipped
evaluated   → queued | skipped
queued      → applied | skipped | closed
applied     → interview | rejected | ghosted | withdrawn
interview   → offer | rejected | withdrawn
offer       → accepted | rejected | withdrawn
```

Any other transition raises a sync rule violation.
