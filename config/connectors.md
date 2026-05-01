# Connectors

Declares which external connectors (MCP servers, integrations) are required for each feature or backend choice. Read by `agents/init-agent.md` during setup to detect gaps and guide installation.

## Connector Registry

| Connector | Required When | Install Command | Notes |
|---|---|---|---|
| Notion MCP | `tracking.backend = notion` OR `logging.backend = notion` | `claude mcp add notion` | Also needs `NOTION_TOKEN` env var and a Notion integration set up at notion.so/my-integrations |
| Gmail MCP | `email.enabled = true` AND `email.provider = gmail` | `claude mcp add gmail` | Requires OAuth consent; see Gmail MCP docs |
| Outlook MCP | `email.enabled = true` AND `email.provider = outlook` | `claude mcp add outlook` | Requires Microsoft OAuth |
| Browser/Playwright | `platforms_enabled` contains any search platform | `claude mcp add playwright` | Needed for web scraping + form-fill submission |

## Detection

`init-agent` checks connector availability by attempting a no-op call to each required connector. If the call fails or the connector is not registered, it surfaces the install instructions inline before continuing.

```
Check:  tracking.backend = notion
Result: Notion MCP not found
Action: "To use Notion as your tracking backend, install the Notion MCP:
         1. Run: claude mcp add notion
         2. Create a Notion integration at notion.so/my-integrations
         3. Set env var: NOTION_TOKEN=<your_token>
         4. Share your tracking database with the integration.
         Re-run init once installed, or choose a different backend (csv / markdown)."
```

## Minimal Setup (No External Connectors)

The system works fully offline with:
- `tracking.backend = csv` or `markdown`
- `logging.backend = csv` or `markdown`
- `email.enabled = false`
- Browser/Playwright MCP still required for search + submission

If Playwright is unavailable, search and auto-submission are disabled. The user can still manually add URLs to the tracking file and let the system enrich + evaluate them.

## Optional Connectors (Future)

| Connector | Purpose |
|---|---|
| Slack MCP | Post daily digest to a Slack channel instead of (or alongside) the log file |
| Calendar MCP | Auto-create calendar blocks when interview invites are received |
| Airtable MCP | Alternative tracking backend |
