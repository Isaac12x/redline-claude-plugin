# Redline Review

Redline Review lets Claude review a Response in an interactive surface with inline edits, comments, and resolved notes. Claude sends the Response text, any Resolved note history, and earlier Responses supplied for a multi-round review to the Redline Worker. The Worker keeps no data, and the plugin does not read conversation history or use shell commands. Submit returns a CriticMarkup Payload to the conversation for Claude to apply.

Use **⋯ → Export** to save the current review as Markdown or Word, or print its redline view to PDF. Export does not Submit or close the review. Connector file downloads depend on host support; Markdown can fall back to clipboard, while blocked Word or print-document downloads show an open-in-browser notice.

The plugin provides the `redline` skill and connects to the public Redline MCP service. To add the connector in Claude, open **Settings → Connectors → Add custom connector** and enter the server URL shown in `.mcp.json`.

## Data and network disclosure

- The plugin ships one skill and one remote MCP server entry (`.mcp.json`, HTTPS, no credentials or account). It runs no scripts, shell commands, or local binaries.
- When you review, Claude calls the `redline` tool on `https://redline-connector.ialbetsram.workers.dev/mcp/claude` with the Response text, any Resolved notes, and any earlier Responses you chose to include. Nothing else is sent, and conversation history is not queried.
- The Worker returns the review surface and keeps no data: no storage, accounts, or analytics.
- The review surface loads no third-party resources. Export and copy actions run locally in your browser.

Privacy policy: https://redline-connector.ialbetsram.workers.dev/privacy
