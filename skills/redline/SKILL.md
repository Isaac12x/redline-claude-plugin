---
name: redline
description: Review a markdown file or the latest response with the Redline connector, then apply each Redline. Use when the user asks to redline, mark up, or review a file or response.
license: Apache-2.0
---

# redline

Uses the `redline` tool from the Redline connector (registered by this plugin's `.mcp.json`).

1. Pick the text to review. If the user named a file, read it and pass its contents verbatim as `markdown`. If the user explicitly identifies a response or excerpt, or provides the text, review exactly that content, including a partial or interrupted response. Otherwise pass the most recent complete assistant response verbatim, including Markdown formatting, lists, and tables. Skip a response visibly marked as stopped or interrupted; if no complete response is available, ask for one instead of calling the tool.
2. Call `redline` with `markdown`. Also pass, when available: `prompt` (the user message the Response answers, verbatim), `responses` (earlier Responses, oldest first) with `prompts` (same order and length, `""` if unknown), and `history` (Resolved notes from earlier Payloads, verbatim).
3. The review surface is an interactive app that renders in claude.ai and the Claude app. If no surface appears (for example in a terminal), do not wait for Submit or claim a review opened. Say the review surface opens in claude.ai or the Claude app, and ask what the user wants changed.
4. When the user Submits, the tool returns a CriticMarkup Payload. The first line is a legend. Unchanged runs are elided as `[… unchanged ¶a–b …]` (¶ = paragraph, list item or heading, 1-based); that text still exists in the source, so edit only at the marked anchors. A comment is an instruction about its highlighted text, not text to insert.
5. Apply every Redline at its anchor: edit the named file in place, or reply with the revised paragraphs for a Response. Treat the `Unanchored:` list and any trailing note as general feedback for the whole document. If the Payload has carries, return one cohesive rewrite integrating each carried point at its target.
6. If the user cancels or there are no changes, say so and invent no edits.

Done when each Redline, each Unanchored entry, and the note are reflected. The user can run `/redline` again on the result for another round.

The user can use **⋯ → Export** to save the document as Markdown or Word, or print it to PDF, even before the first edit. An export is a separate review artifact, not a Submit; do not apply its edits or comments unless the user explicitly asks you to.
