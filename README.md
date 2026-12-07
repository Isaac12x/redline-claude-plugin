# Redline Review

Redline Review lets Claude review a Response in an interactive surface with inline edits, comments, and resolved notes. Claude sends the Response text, any Resolved note history, and earlier Responses supplied for a multi-round review to the Redline Worker. The Worker keeps no data, and the plugin does not read conversation history or use shell commands. Submit returns a CriticMarkup Payload to the conversation for Claude to apply.

Use **⋯ → Export** to save the current review as Markdown or Word, or print its redline view to PDF. Export does not Submit or close the review. Connector file downloads depend on host support; Markdown can fall back to clipboard, while blocked Word or print-document downloads show an open-in-browser notice.

## What is included

- **Remote connector** (`.mcp.json`): the `redline` MCP tool for claude.ai and the Claude app. Add it from the plugin directory, or via **Settings → Connectors → Add custom connector** with the URL in `.mcp.json`.
- **`chat-surface` skill**: tells Claude to open the review surface for a Response in chat.
- **`redline` skill and `/redline [file|dir]` command** (Claude Code): review a local markdown file, or this session's Responses, in a browser page on your machine, then Claude applies your changes. Runs `node ${CLAUDE_PLUGIN_ROOT}/skills/redline/bin/redline.js` (one bundled, unminified file; needs Node 20+).

## Install

- Claude directory: install "Redline Review" from the plugin directory.
- Claude Code: `/plugin marketplace add Isaac12x/redline-claude-plugin`, then `/plugin install redline-review@redline-claude-plugin`.

## Data and network disclosure

- **Connector (chat)**: Claude calls the `redline` tool on `https://redline-connector.ialbetsram.workers.dev/mcp/claude` with the Response text, any Resolved notes, and any earlier Responses you chose to include. Nothing else is sent, and conversation history is not queried. The Worker keeps no data: no storage, accounts, or analytics. The review surface loads no third-party resources; export and copy actions run locally in your browser. No credentials or account.
- **Local CLI (Claude Code)**: starts an HTTP server bound to `127.0.0.1` on a random port and opens it in your default browser (`open` on macOS, `xdg-open` on Linux, `rundll32 url.dll` on Windows; set `REDLINE_NO_OPEN=1` to skip). Setting `REDLINE_BIND_ADDRESS` binds another address (for example your LAN IP, for phone review) behind a random token URL; it exits after 30 minutes idle (`REDLINE_TIMEOUT` ms). It makes no outbound network requests and sends nothing to any server. It reads the markdown file you name (or this session's transcripts under `~/.claude/projects` when no file is given) and stores review state and history under `~/.redline`.

Privacy policy: https://redline-connector.ialbetsram.workers.dev/privacy
