---
name: brain-graph
description: Render the user's Alexandria brain knowledge graph interactively in chat using the brain's built-in MCP App view. Use when the user asks to see their brain, view their knowledge graph, map connections around a topic, or explore note neighborhoods visually.
---

# Brain Graph

Display the owner's Alexandria knowledge graph inside Antigravity.

## Workflow

1. Call `graph_view` on the `alexandria-brain` MCP server (passing a focus query or note when the user asks to map a specific topic, person, or area).
2. Let the interactive MCP App render inline; include a brief plain-language summary of what the view highlights so the answer remains useful even on surfaces that display text only.
3. Offer to drill into any cluster or note via `neighbors` and `read_file`.
