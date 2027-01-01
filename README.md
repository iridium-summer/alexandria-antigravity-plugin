# Alexandria for Google Antigravity

**Alexandria is the agent operating system for knowledge work: plain-text notes on your computer that Claude, ChatGPT, and Antigravity read and update through MCP.**

Connect your private [Alexandria](https://alexandria.computer) brain to Google Antigravity across desktop, web, CLI, and **Antigravity Mobile (Remote Agents)**.

## What this plugin provides

- **Hosted MCP connection (`alexandria-brain`):** Connects to `https://mcp.alexandria.computer` over Streamable HTTP with OAuth 2.1 + PKCE. During sign-in with your Alexandria account, you choose which brain to connect; the connection is isolated to that single brain and can be revoked anytime under **Connected apps** on your Alexandria account page.
- **Brain guidelines (`rules/AGENTS.md`):** Keeps the agent grounded in your brain's facts, qualifiers, voice guide, hosted chat journal, and inbox notices without narrating internal plumbing.
- **Specialized subagents (`agents/`):**
  - `brain-researcher` — read-only multi-hop retrieval with provenance and qualifiers preserved.
  - `brain-debrief` — distills decisions and follow-ups from a session into a clean capture proposal for your approval.
  - `brain-drafter` — drafts replies in your mined voice using your voice guide and recipient context (never sends).
- **Skills (`skills/`):**
  - `brain-brief` — executive morning briefings and meeting/person prep.
  - `brain-draft` — voice-matched outbound drafting (draft only; you send).
  - `brain-recall` — search, skim, follow links, and read primary notes from your brain.
  - `brain-capture` — save facts, patch or create notes, capture to your inbox, and forget lines safely.
  - `brain-graph` — render your full or focused interactive knowledge graph inline via Alexandria's MCP App.
  - **`/ax-*` slash-command playbooks (17):** `ax-artifacts`, `ax-capabilities`, `ax-capture`, `ax-daily-plan`, `ax-daily-progress`, `ax-federation`, `ax-files`, `ax-gdocs`, `ax-graph`, `ax-health`, `ax-history`, `ax-inbox`, `ax-ingestion`, `ax-learn`, `ax-pair-with-brain`, `ax-query`, `ax-settings` — lightweight wrappers that load the live playbook from your connected brain via `skill_read` so `/ax-*` commands stay current across Desktop, Web, CLI, and Mobile.

## Requirements

- An [Alexandria](https://alexandria.computer) account with a brain whose hosted copy is enabled (encrypted-only brains stay local to your Mac and are not reachable from cloud Remote Agents).

## Local validation and testing

```bash
agy plugin validate --strict .
agy plugin install .
```

## Privacy, security, and terms

- Public OAuth 2.1 client using PKCE (`S256`); no credentials or secrets are stored in this plugin.
- Every token is scoped to the single brain you approve on `id.alexandria.computer/connect` and verified independently by both Alexandria's front door and your brain's container.
- Conversations inside Antigravity are governed by Google's terms; use of Alexandria is governed by [alexandria.computer/terms](https://alexandria.computer/terms), [alexandria.computer/privacy](https://alexandria.computer/privacy), and [alexandria.computer/security](https://alexandria.computer/security).

## Support and license

- Questions or support: [hello@alexandria.computer](mailto:hello@alexandria.computer).
- Plugin manifest, rules, and skill definitions are licensed under the [MIT License](LICENSE) (`© 2026 Iridium Summer LLC`).
