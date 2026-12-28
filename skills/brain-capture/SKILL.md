---
name: brain-capture
description: Save facts, decisions, notes, edits, and inbox captures into the user's Alexandria brain, or forget specific lines on request. Use when the user asks to remember something, file notes or takeaways, update an existing note, drop something in their brain inbox, or forget a stored fact.
---

# Brain Capture

Persist durable knowledge into the connected `alexandria-brain` MCP server cleanly and accurately.

## Choosing the right write

- **Quick durable fact or preference:** Use `remember` so it lands cleanly in the brain's memory without creating clutter.
- **New or updated note:** First `search` to avoid creating duplicates. Update an existing note with `note_patch` when one already covers the topic, or create/replace with `note_save` when a dedicated note is warranted.
- **Quick inbox capture (for later triage):** Discover `capture_inbox` via `tool_find` and invoke it with `tool_run` so raw notes, links, or takeaways are staged safely in the brain's inbox.
- **Forgetting a fact:** Call `forget` with the exact text or reference from an earlier read. Never guess which line to delete; if `forget` returns candidate lines, confirm with the owner first.
- **Conversation learning:** Use `chat_append` when logging substantive takeaways from a session so the brain's learning loop stays current.

## Guardrails

- Confirm destructive or outward-facing actions explicitly before invoking any sensitive tool via `tool_run`.
- Summarize what was saved in one or two plain sentences rather than printing raw tool payloads or internal paths.
