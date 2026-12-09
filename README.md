# Redline

Redline lets Claude review a Response in an interactive surface with inline edits, comments, and resolved notes. Claude sends the Response text, optionally the user message it answers, any Resolved note history, and earlier Responses (with their user messages) supplied for a multi-round review to the Redline Worker. The Worker keeps no data. The connector never queries conversation history itself; Claude passes only the fields above from the current chat. The plugin uses no shell commands. Submit returns a CriticMarkup Payload to the conversation for Claude to apply.

Use **⋯ → Export** to save the current review as Markdown or Word, or print its redline view to PDF. Export does not Submit or close the review. Connector file downloads depend on host support; Markdown can fall back to clipboard, while blocked Word or print-document downloads show an open-in-browser notice.

## What is included

This plugin contains no executable code: only Markdown and JSON.

- **Remote connector** (`.mcp.json`): the `redline` MCP tool. Add it from the plugin directory, or via **Settings → Connectors → Add custom connector** with the URL in `.mcp.json`.
- **`chat-surface` skill**: tells Claude to open the review surface for a Response in chat.
- **`redline` skill and `/redline [file]` command**: Claude passes a file's contents (or the latest response) to the connector as `markdown`, then applies the returned CriticMarkup Payload.

## Claude Code

The plugin registers the connector in Claude Code, and the tool call works there. The review surface is an interactive MCP App that renders in claude.ai and the Claude app, not in the terminal. In Claude Code the tool returns only a text acknowledgment, so Claude says the review surface opens in claude.ai or the Claude app and asks what to change instead of waiting for Submit.

An offline command-line version exists as a separate project: https://github.com/Isaac12x/redline

## Install

- Claude directory: install "Redline" from the plugin directory.
- Claude Code: `/plugin marketplace add Isaac12x/redline-claude-plugin`, then `/plugin install redline@redline-claude-plugin`.

## Data and network disclosure

- **Connector (chat)**: Claude calls the `redline` tool on `https://redline.fortisvincere.com/mcp/claude` with the Response text and, optionally, the user message it answers (`prompt`), any Resolved notes (`history`), and earlier Responses (`responses`) with the user messages they answer (`prompts`). User messages are used only to label Responses in the review picker. Nothing else is sent; the connector does not query conversation history itself, Claude supplies these fields from the current chat. The Worker keeps no data: no storage, accounts, or analytics. The review surface loads no third-party resources; export and copy actions run locally in your browser. No credentials or account.
- **No local code runs.** The plugin runs no scripts, spawns no processes, and reads no environment variables or files on its own. With `/redline [file]`, Claude reads the file you name, sends its contents to the connector, and edits that file in place with your submitted changes.

Privacy policy: https://redline.fortisvincere.com/privacy
