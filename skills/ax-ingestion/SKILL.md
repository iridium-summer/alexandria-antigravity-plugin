---
name: ax-ingestion
description: "File pasted or uploaded content cleanly into your Alexandria brain."
---

# `/ax-ingestion`

Stage pasted or uploaded content, propose a filing manifest for owner approval, and file it into the brain.

## Workflow

1. Call `skill_read` on the `alexandria-brain` MCP server with `ax-ingestion` to load the brain's live playbook.
2. If `skill_read` reports that `ax-ingestion` is not enabled on this brain (for example, an optional module is off), tell the owner plainly rather than improvising.
3. Follow the loaded playbook faithfully using `alexandria-brain` MCP tools (`search`, `skim`, `neighbors`, `read_file`, `note_save`, `note_patch`, `remember`, `forget`, `chat_append`, `graph_view`, `tool_find`, `tool_run`).
4. Respect all approval and safety boundaries: never send outbound messages, push to peer brains, or delete data without explicit owner approval in this conversation.
5. Speak plainly about what you found or did — do not narrate internal tool names, file paths, or raw JSON unless asked.
