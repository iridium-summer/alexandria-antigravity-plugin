---
name: ax-artifacts
description: "Make a page, chart, or report to view from your Alexandria brain."
---

# `/ax-artifacts`

Create or inspect interactive pages, charts, and reports from your brain.

## Workflow

1. Call `skill_read` on the `alexandria-brain` MCP server with `ax-artifacts` to load the brain's live playbook.
2. If `skill_read` reports that `ax-artifacts` is not enabled on this brain (for example, an optional module is off), tell the owner plainly rather than improvising.
3. Follow the loaded playbook faithfully using `alexandria-brain` MCP tools (`capabilities`, `profile`, `search`, `skim`, `neighbors`, `read_file`, `note_save`, `note_patch`, `capture_inbox`, `remember`, `forget`, `graph_view`, `manual`, `skills`, `tool_find`, `tool_run`).
4. Respect all approval and safety boundaries: never send outbound messages, push to peer brains, or delete data without explicit owner approval in this conversation.
5. Speak plainly about what you found or did — do not narrate internal tool names, file paths, or raw JSON unless asked.
