---
name: ax-federation
description: "Send a note, task, or reply to a paired peer's Alexandria brain or manage peer items."
---

# `/ax-federation`

Compose, preview, and on explicit owner approval push items to paired peer brains or archive held items.

## Workflow

1. Call `skill_read` on the `alexandria-brain` MCP server with `ax-federation` to load the brain's live playbook.
2. If `skill_read` reports that `ax-federation` is not enabled on this brain (for example, an optional module is off), tell the owner plainly rather than improvising.
3. Follow the loaded playbook faithfully using `alexandria-brain` MCP tools (`search`, `skim`, `neighbors`, `read_file`, `note_save`, `note_patch`, `remember`, `forget`, `chat_append`, `graph_view`, `tool_find`, `tool_run`).
4. Respect all approval and safety boundaries: never send outbound messages, push to peer brains, or delete data without explicit owner approval in this conversation.
5. Speak plainly about what you found or did — do not narrate internal tool names, file paths, or raw JSON unless asked.
