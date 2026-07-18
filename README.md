# n8n — Meeting Transcript → Tracked Action Items

![Meeting workflow and extracted action items](docs/screenshot.png)
*The n8n workflow (left) and its output (right): each action item with owner, due date, priority, and source quote - vague items are honestly left with a blank due date.*

An [n8n](https://n8n.io) workflow that turns a raw meeting transcript into a
clean, tracked list of **agreements** and **action items** (task, owner, due
date, priority, and the exact source quote), appends each item to a Google
Sheet, and prints a plain-text summary.

Built with **Claude (Anthropic API)** for extraction. Designed to be reliable
enough to run in one click on a live client call.

## What it does

```
Run Demo → Read Transcript File → Extract Text → Prepare Claude Request
  → Claude Extract Action Items → Validate Meeting JSON → Valid JSON?
      ├─ valid → Split Action Items → Append to Sheet → Build Summary
      └─ invalid → Malformed — Stop & Show   (visible error, nothing written)
```

- **Honest extraction.** The prompt forbids inventing owners or dates — a field
  is left blank when the transcript doesn't state it. Today's date is injected
  so relative references ("by Friday", "end of the month") resolve to real
  `YYYY-MM-DD` dates.
- **Validated output.** The model's reply is parsed and structurally checked.
  Malformed JSON is routed to a visible error node instead of silently writing
  bad rows to the sheet.
- **Traceable.** Every action item carries the exact transcript line that
  justifies it.

## Files

| File | Purpose |
|------|---------|
| `meeting_action_items_workflow.json` | The importable n8n workflow |
| `meeting_transcript.txt` | A realistic sample transcript (consulting client call, 6 action items, one deliberately vague/no-date) |

## Setup

1. **Import** — n8n → *Workflows → Import from File* → `meeting_action_items_workflow.json`.
2. **Anthropic** — open *Claude Extract Action Items* and select your Anthropic API credential.
3. **Google Sheet** — open *Append to Action Items Sheet*, pick your document + tab.
   First-row headers must be exactly:
   `task | owner | due date | priority | agreement context | source quote`
4. **Transcript path** — *Read Transcript File* points at `meeting_transcript.txt`;
   update the absolute path if your file lives elsewhere.

## Test checklist

1. Click **Run Demo** — every node should go green and finish on **Build Summary**.
2. Open **Build Summary** — confirm the agreements, the action-item count, and
   that items with no stated due date are shown blank (not invented).
3. Check the Google Sheet — one row per action item, owners filled, the vague
   task left with an empty due date.

To rehearse the failure path, feed the model nonsense (or truncate `max_tokens`)
and confirm the run stops red at **Malformed — Stop & Show** with nothing written.

## License

MIT — see [LICENSE](LICENSE).
