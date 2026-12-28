# 40 checks for an existing interface

Use the section that fits the problem. Keep the current design throughout. A visual convention is only worth mentioning if it causes an observable problem. Visual fixes stay outside this pass.

## Words and trust

| Check | What to look for |
| --- | --- |
| 1. Action | Follow the handler. Does “Next” charge a card, send a message, or just open a preview? Name the actual outcome. |
| 2. Plain language | Can someone scan the heading and predict the contents? “Invoices” is enough for a list of invoices. |
| 3. Audience | Translate internal terms into the reader's vocabulary. A customer might know “Delivery address” where the service uses “Destination entity.” Keep precise terms experts rely on. |
| 4. Hype | Replace broad promises with a verifiable capability. “Export hours to payroll” tells people what they can do. |
| 5. Help text | Does it add a constraint, consequence, or decision? Keep “Visible to everyone on your team.” Cut a restatement of the label when the layout allows. |
| 6. Overlines | Does the small label above a heading identify a workspace, section, or context? Never remove useful orientation. Flag redundant decoration only if it gets in the way. |
| 7. Sequence | Does the order matter? Reserve step language for a real sequence. Avoid implying that unrelated choices are mandatory. |
| 8. Error | Use a confirmed cause, the affected item, and a recovery action when available. An unknown failure gives no basis to blame the network or the person. |
| 9. Symbols | Can a reader understand the text without decorative punctuation or unusual glyphs? Preserve meaningful symbols, units, keyboard shortcuts, and local writing conventions. |
| 10. Evidence | Trace metrics, ratings, endorsements, and scarcity claims to a source. Keep sample data clearly identified. Never turn an unknown value into zero. |

## Interaction and feedback

| Check | What to look for |
| --- | --- |
| 11. Freshness | Does “Live” reflect a real connection? Use existing status text to distinguish a current result, a last known result, and a failed refresh. |
| 12. Primary action | Can someone tell which action completes the task and which previews it? Clarify competing labels. Leave button hierarchy and variants alone. |
| 13. Dialogs | Can someone cancel a second prompt and return to the right field with the draft intact? Fix lost focus or state. Flag any need to restructure the flow. |
| 14. Row targets | Does a row that already looks actionable work across its intended target? Preserve keyboard access, text selection, and independent menus, links, or checkboxes. Avoid nested buttons. |
| 15. Input methods | Compare pointer, keyboard, and touch behavior. Check that row feedback matches the active target and that a hover-only action has an accessible equivalent. |
| 16. Loading | Does one loading region announce itself multiple times? Keep the existing placeholder and avoid duplicate announcements or conflicting progress signals. |
| 17. Late data | On a slow response, can a tap land on the wrong target? Keep stable identities and existing space reservations. Check that refreshes respect in-progress edits. |
| 18. Notifications | Does a toast duplicate an obvious state change? Retain meaningful confirmation, undo, failure details, and screen reader feedback. Flag changes to visible notification patterns. |
| 19. Exceptions | If every row has a badge, can someone spot the one requiring action? State the exception precisely within the existing slot. Preserve status information and styling. |
| 20. Scrolling | Can the last item be reached with keys and touch? Check scroll restoration and focus traps. Leave scrollbar styling and visibility intact. |

## Consistency across screens

| Check | What to look for |
| --- | --- |
| 21. Same product | Does the same action have the same name and effect in adjacent views? Distinguish deliberate differences such as “Save draft” and “Publish.” |
| 22. Real precedent | Compare an established flow in this product or a supplied reference. Use it to resolve behavior and wording questions without importing its look. |
| 23. Second pass | Read the result once more. What can be cut without losing meaning, discoverability, accessibility, or layout stability? Stop once each remaining phrase helps. |
| 24. Defaults | Did a local override break an existing primitive's behavior? Prefer the existing behavior where the rendered component and its appearance stay the same. |
| 25. Values | Use the product's existing locale formatters for dates, quantities, and money. Preserve precision, time zones, and currency. Check zero, missing, and long values. |
| 26. Numeric comparison | Can readers compare like units and distinguish decimals from thousands? Report misaligned columns that impede comparison. Keep alignment styles and type unchanged. |
| 27. Page width | Does moving between sibling views shift a repeated target? Check for a loading or scroll bug before flagging a layout issue. |
| 28. Alignment | Can someone tell which label belongs to which field? Repair incorrect label associations. Report confusing visual alignment without moving elements. |
| 29. Type hierarchy | Do equivalent headings communicate equivalent structure? Correct semantics only if the current rendering is preserved. Keep every font and size. |
| 30. Nested corners | Is a child clipping content or a focus indicator? Report the affected state. A difference in radius alone is harmless. |

## Visual cues to inspect, never restyle

| Check | What to look for |
| --- | --- |
| 31. Edge accents | Could a colored stripe be mistaken for selection or an error? Verify that the real state is available through existing text or semantics. |
| 32. Effects | Is a glow or gradient obscuring text or mimicking focus? Retain brand effects. Report the specific unreadable text or ambiguous state. |
| 33. Emoji | Does an emoji carry a control's entire meaning or cause a duplicate announcement? Check its accessible name. Keep the artwork. |
| 34. Sparkles | Can someone tell whether an action summarizes, rewrites, or sends? Name the behavior in the existing label or accessible name. Keep the icon. |
| 35. Color | Would someone who cannot distinguish the hues still know which item failed? Check text equivalents and programmatic state. Flag missing visible cues. |
| 36. Containers | Do nested outlines make an ordinary group look editable? Verify actual field boundaries and group names. Leave borders and panels intact. |
| 37. Images | Is a mock image presented as evidence of a real item? Verify the caption and alternative text. Never invent a description or substitute an asset. |
| 38. Backgrounds | Does a decorative grid look like data or make labels hard to read? Identify the exact confusion. Keep patterns and textures. |
| 39. Motion | Does an entrance effect delay input, hide content on failure, or ignore a reduced-motion preference? Distinguish blocked behavior from the animation itself. |
| 40. Arrows | Does a directional icon imply another step when the action commits immediately? Clarify the label. Keep meaningful navigation cues and iconography. |
