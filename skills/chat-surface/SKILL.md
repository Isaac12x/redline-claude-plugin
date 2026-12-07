---
name: redline-chat-surface
description: Open Redline for the entire latest assistant response when the user mentions @Redline, or review a specifically scoped Response or excerpt.
---

# Redline in chat

When the user mentions `@Redline` without naming a scope, immediately call the `redline` tool on the entire most recent preceding assistant response, verbatim, including its Markdown formatting, lists, and tables. Do not ask which part to review, even when the response is long. If the user names a narrower scope, send exactly the specified excerpt or content verbatim. If the user names a prior response or section and it is available in context, use that text; ask only when the requested content cannot be identified or no preceding assistant response is available. Pass the chosen Response verbatim as `markdown`. Pass Resolved notes from earlier Payloads as `history` and any earlier Responses in chronological order as `responses`.

Wait for the user to Submit in the Redline surface before applying edits. If the tool returns only text and no interactive surface appears, do not wait for Submit or claim a review opened; explain that the interactive review did not open and ask what they want changed, then continue in chat. Treat the returned CriticMarkup Payload as instructions for the supplied Response: apply every edit and comment at its anchor, and apply any trailing note across the Response. Do not insert a comment as literal text unless the user asks for that. The Payload shows only changed passages with context; unchanged runs are elided as `[… unchanged ¶N–M …]`. Reply with only the revised paragraphs, not the whole Response, unless the user asks for the full version. If the Payload contains carries, return one cohesive rewritten Response integrating each carried point at its target. If the user cancels or there are no changes, do not invent edits. If the surface is unavailable, ask what they want changed and continue in chat without claiming a review was opened.

The user can choose **⋯ → Export** to save or print the current review without submitting it; exports are not instructions to apply edits.
