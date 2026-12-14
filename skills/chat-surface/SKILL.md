---
name: redline-chat-surface
description: Open Redline for the entire latest assistant response when the user mentions @Redline, or review a specifically scoped Response or excerpt.
---

# Redline in chat

When the user mentions `@Redline` without naming a scope, call the `redline` tool on the most recent complete preceding assistant response, verbatim, including its Markdown formatting, lists, and tables. Skip an assistant response visibly marked as stopped or interrupted; if no complete preceding response is available, ask for one instead of calling the tool. Do not ask which part to review, even when the response is long. If the user names a narrower scope, explicitly selects text, names a specific response or section, or provides text, review exactly that content as requested, including a partial or interrupted response. Pass the chosen text verbatim as `markdown`. Pass Resolved notes from earlier Payloads as `history` and any earlier Responses in chronological order as `responses`.

Wait for the user to Submit in the Redline surface before applying edits. If the tool returns only text and no interactive surface appears, do not wait for Submit or claim a review opened; explain that the interactive review did not open and ask what they want changed, then continue in chat. Treat the returned CriticMarkup Payload as instructions for the supplied Response: apply every edit and comment at its anchor, and apply any trailing note across the Response. Do not insert a comment as literal text unless the user asks for that. The Payload shows only changed passages with context; unchanged runs are elided as `[… unchanged ¶N–M …]`. Reply with only the revised paragraphs, not the whole Response, unless the user asks for the full version. If the Payload contains carries, return one cohesive rewritten Response integrating each carried point at its target. If the user cancels or there are no changes, do not invent edits. If the surface is unavailable, ask what they want changed and continue in chat without claiming a review was opened.

The user can use **⋯ → Export** to save the document as Markdown or Word, or print it to PDF, even before the first edit. An export is a separate review artifact, not a Submit; do not apply its edits or comments unless the user explicitly asks you to.
