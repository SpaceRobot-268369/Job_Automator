# Tracking Agent

Thin agent that mediates all tracking writes. Other agents call the tracking interface directly for reads but route writes through this agent so every change is logged consistently.

## Why This Exists

Without a single chokepoint:
- Each agent would have to remember to log its own write.
- Status transition validation would be duplicated.
- Inconsistent `notes` formatting.

This agent normalizes all of that.

## Operations

### `apply_update(id, fields, source_agent)`
1. Load current row.
2. Validate status transition against `tracking/status-enum.md`.
3. Call `tracking.update_row(id, fields)`.
4. Emit log entry attributed to `source_agent`:
   ```
   <source_agent> update_row <id> → ok — <field>: <old> → <new>
   ```

### `apply_create(row, source_agent)`
1. Validate required fields.
2. Call `tracking.create_row(row)`.
3. Emit log entry:
   ```
   <source_agent> create_row <id> → ok — source=<source>, url=<url>
   ```

### `apply_note(id, note_text, source_agent)`
Append to `notes` (never overwrite). Log accordingly.

## Reads Are Direct

Agents call `tracking.find_by_*`, `list_by_*`, `list_incomplete` directly via the interface. No need to route reads through this agent.
