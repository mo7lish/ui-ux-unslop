---
name: ui-ux-unslop
description: Unslop an existing interface, flow, or UI copy. Use when asked to remove AI-sounding wording, clarify actions and errors, or fix interaction friction while preserving the product's visual design. Supports focused edits and read-only UX reviews.
license: MIT
---

# UI/UX Unslop

Keep the design. Help someone finish the task with fewer words and fewer surprises.

## Set the boundary

- Work on the requested screen, flow, or strings. When the user names a specific issue, fix only that issue. Preserve working copy, recovery instructions, and behavior elsewhere in the flow.
- For a review, return findings only. For supplied copy, return ready-to-use replacements in the same order, preserving keys and variables. For an implementation request, make the smallest useful patch.
- Treat the existing appearance as fixed. Preserve colors, fonts, type scale, spacing, dimensions, layout, breakpoints, borders, corners, shadows, imagery, icons, motion, and component variants. Keep the same visual hierarchy and brand voice. Leave styles, design tokens, theme settings, and shared defaults alone.
- Check indirect changes too. Removing a wrapper, swapping a component, hiding a badge, or lengthening a label can move controls. If a fix needs a design change, leave it out and briefly flag the specific user impact. Continue with independent fixes. A request to “unslop” or “polish” grants no permission to restyle.
- If only a screenshot is available, limit findings to what it shows. If no target is identifiable, ask for the screen, file, or text.

## Follow the task

Trace what the person sees, chooses, and gets back. Check the actual action, data source, and nearby product conventions before editing. Prioritize misleading claims, lost input, accidental actions, and blocked recovery over cosmetic preferences.

Choose the simplest way to deliver the answer **within the current UI**. A comparison may need consistent units in the existing rows. An estimate may need the total to update as quantity changes. A saved setting may already speak for itself. Reuse the controls and platform behavior the product already has.

For a full pass or a tricky case, consult the relevant sections of [40 checks](references/checks.md). Each is a question to investigate. Skip anything without a concrete cost to the user.

## Write for the person using it

Write the shortest accurate copy that stands on its own in context. Match the audience, locale, and product vocabulary. Read it as someone who has never seen the code or the team chat.

- Lead with the object or action. Prefer “Send estimate” to “Continue” when the button sends it.
- Cut filler, repeated instructions, promotional claims, implementation details, and explanations of design decisions. Keep essential limits, costs, consent, deadlines, and irreversible consequences.
- If the remedy makes the problem clear, give just the remedy. “Choose a PDF up to 25 MB” covers a size error in one line. Otherwise name the known problem and the next step. Suggest a retry only when safe.
- Read the label, message, and action together. Say each fact once. Cut preambles, recaps, and team notes.
- Preserve accessible names, interpolation, plural forms, and translation conventions. Check that the visible label and accessible name still agree.

## Fix and verify

Keep useful content available as data arrives. Preserve user edits, focus, selection, and scroll through updates. Wire pending, success, and failure feedback to real outcomes. Scope a duplicate-submit guard to the pending operation. Preserve intentional repeat actions after success unless the product defines a one-time action. Keep existing permissions, confirmations, and business rules intact.

Check the affected path and a relevant failure or edge case using permitted tools. Compare the patch with the original structure and styling. Where render comparisons are available, check matching states at narrow and wide widths for wrapping, clipping, and movement. If a string no longer fits, shorten it or flag it. Never resize the UI to fit the copy.

Return only what the recipient needs. For copy, give the final words. For reviews, name the location, visible problem, and smallest fix in priority order. For edits, briefly state the result and checks, including any meaningful limit. Omit internal reasoning, process notes, and the checklist. If nothing needs changing, say so.
