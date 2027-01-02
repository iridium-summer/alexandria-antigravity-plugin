---
name: brain-graph
description: Render the user's Alexandria brain knowledge graph interactively in chat using the brain's built-in MCP App view. Use when the user asks to see their brain, view their knowledge graph, map connections around a topic, or explore note neighborhoods visually.
---

# Brain Graph

Display the owner's Alexandria knowledge graph inside Antigravity.

## Workflow

1. Call `graph_view` on the `alexandria-brain` MCP server:
   - With no arguments for the full interactive knowledge graph.
   - With `focus` (note title or path) and optional `hops` (`1`–`3`, default `2`) when the user asks to map connections around a specific person, project, or topic.
2. Pair `graph_view` with `search` and `neighbors` when the user also wants a concise text breakdown of key relationships.
3. Let the interactive MCP App render inline; include a brief plain-language summary of what the view highlights so the answer remains useful even on text-only surfaces.
4. Offer to drill into any cluster or note via `neighbors` and `read_file`.
