---
name: ax-files
description: "Store, browse, attach, move, trash, or restore files in your Alexandria Brain Drive and create canonical file cards."
---

# `/ax-files`

Store working deliverables on your Brain Drive, attach documents to your knowledge graph with canonical `<Stem> (<ext>).md` file cards, or browse, inspect, organize, trash, and restore files.

## Workflow

1. Call `skill_read` on the `alexandria-brain` MCP server with `ax-files` to load the brain's live playbook.
2. If `skill_read` reports that `ax-files` is not available on this brain, tell the owner plainly rather than improvising.
3. Follow the unified **"Store a file in Alexandria"** rule faithfully:
   - **Working deliverable / raw file to browse or share** → `file_put` into `Brain/<Area>/…` (auto-seals as `<path>.age` when classified; appears live in Orion and Chat Output Cards).
   - **Document belonging to the knowledge graph** → `note_attach` (writes bytes to `Brain/Areas/<Area>/Files/`, commits the canonical `<Stem> (<ext>).md` file card in git, and returns extracted text for ingestion; preserves `classification` auto-sealing on both).
   - **Backend-agnostic across Alexandria HD:** works identically whether Alexandria HD is backed by Alexandria Storage (GCP) or Your Own S3 Bucket (`location: bucket`).
4. Use the owner's direct core file tools (`file_list`, `file_get`, `file_put`, `note_attach`) when available, and discover/invoke additional Drive verbs (`file_stat`, `file_move`, `file_copy`, `file_mkdir`, `file_rmdir`, `file_delete`, `file_trash_list`, `file_restore`, `file_changes`, `file_url`, `file_upload_url`) via `tool_find` and `tool_run`. Respect `capabilities().access.level` — never attempt owner-only Drive operations on a member seat.
5. Respect all safety and folder boundaries: store brain-authored files under `Brain/`, never reorganize the owner's top-level folders (`Desktop/`, `Documents/`, `Downloads/`, `Import/`, `Chat/Attachments/`) unasked, pass `classification: "highly-confidential"` or `"confidential"` whenever sensitive, and never trash or permanently purge files without explicit owner approval in this conversation.
6. Speak plainly about what you stored, found, or organized — do not narrate internal tool names, storage buckets, or raw JSON unless asked.
