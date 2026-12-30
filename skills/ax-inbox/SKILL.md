---
name: ax-inbox
description: "Check what is waiting in your Alexandria brain's inbox (peer messages, emails, captures)."
---

# `/ax-inbox`

List pending items waiting in your brain's inbox, open items to read in full, and offer next moves (read-only).

## Workflow

1. Call `skill_read` on the `alexandria-brain` MCP server with `ax-inbox` to load the brain's live playbook.
2. If `skill_read` reports that `ax-inbox` is not enabled on this brain (for example, an optional module is off), tell the owner plainly rather than improvising.
3. Follow the loaded playbook faithfully using `alexandria-brain` MCP tools (`search`, `skim`, `neighbors`, `read_file`, `note_save`, `note_patch`, `remember`, `forget`, `chat_append`, `graph_view`, `tool_find`, `tool_run`).
4. Respect all approval and safety boundaries: never send outbound messages, push to peer brains, or delete data without explicit owner approval in this conversation.
5. Speak plainly about what you found or did — do not narrate internal tool names, file paths, or raw JSON unless asked.
