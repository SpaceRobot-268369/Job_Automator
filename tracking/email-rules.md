# Email Rules (FUTURE)

How `agents/email-agent.md` will translate inbox events into tracking status changes. Not active until `config.email.enabled = true`.

## Source

`workflows/email-check.md` runs on `config.email.check_interval_hours`. It pulls messages with the configured label/folder.

## Matching an Email to a Row

For each new email, in order:

1. **By thread reference** — if the email is in a thread that previously included a confirmation matching an `application.confirmation` value, link to that row.
2. **By sender domain** — match `from` domain against `tracking.url` host (`careers.acme.com` → applications at `acme.com`).
3. **By company name in subject/body** — fuzzy match against `tracking.company` for rows in `applied` or `interview` status.

If no match → leave email unprocessed and log a `tracking-agent email_unmatched` entry.

## Classification

`config/prompts/status-classifier.md` reads the email and returns one of:

| Classification | Resulting Action |
|---|---|
| `interview_invite` | `update_row(id, { status: "interview", notes: <append summary> })` |
| `rejection` | `update_row(id, { status: "rejected" })` |
| `offer` | `update_row(id, { status: "offer" })` |
| `request_for_info` | log as actionable; do NOT auto-respond |
| `auto_acknowledgement` | log as info; no status change |
| `unrelated` | ignore |

## Safety

- Never send replies. The agent reads only.
- Never delete or archive emails.
- Status downgrades (e.g. `offer → applied`) are not permitted via email; require user manual action.

## Privacy

Email bodies are summarized into `notes` (max 500 chars). Full body never written to tracking or logs.
