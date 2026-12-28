# 40 checks for an existing interface

For a full pass, read each row and assess it against the available evidence. For focused work, use the affected rows. The last column identifies the original video and point, so `2.06` means part 2, point 6. The checks are grouped by task.

The existing design is fixed. **Report** means identify the consequence and leave the visual or structural change unimplemented. A harmless design choice does not need a finding. When the underlying state is wrong, restore the existing correct state without restyling it.

## Words and trust

| # | Inspect | Test and response | Source |
| --- | --- | --- | --- |
| 1 | Action labels | Follow the handler through its first real effect. “Continue” might preview, pay, or send. Name that effect. Check both the visible label and accessible name. | 2.06 |
| 2 | Plain language | Read headings without their subtext. Could someone predict the contents? Prefer “Backups” to a reassuring slogan that conceals the task. | 1.04 |
| 3 | Customer vocabulary | Compare terms with the words customers use in the product. Replace an internal state such as “Retrieval initiated” with the observed outcome, such as “Returning to dock.” Keep precise terms experts rely on. | 4.06 |
| 4 | Generic promises | Ask what “effortless” or “powerful” tells a person to expect. Replace it with a verified action such as “Export hours to payroll.” Preserve deliberate brand voice. | 3.07 |
| 5 | Helper text | Hide the sentence mentally. Would the next choice change? Cut repeated directions when safe. Retain constraints, such as who will see a shared file. | 1.02 |
| 6 | Labels above headings | Check whether a small label identifies an account, section, or scope. If it only repeats the title, avoid echoing it in adjacent copy. Report removal if it changes the layout. | 2.04 |
| 7 | Numbered items | Can a person complete item three before item one? Reserve step language for dependencies. If the page numbers unrelated benefits decoratively, report any false sense of required order. | 4.09 |
| 8 | Error recovery | Trigger a known validation error and an unknown failure separately. Name the relevant constraint and safe next step. Never guess at the cause or invite an unsafe retry. | 4.03 |
| 9 | Punctuation | Read the label aloud and with its units. Remove punctuation used only for emphasis. Preserve local writing conventions, meaningful symbols, keyboard shortcuts, and mathematical signs. | 2.08 |
| 10 | Evidence | Trace ratings, figures, time estimates, testimonials, and urgency to their source. Distinguish sample, missing, stale, and zero. If provenance is unknown, flag it without inventing a replacement or calling it fake. | 2.09 |

## Actions, waiting, and recovery

| # | Inspect | Test and response | Source |
| --- | --- | --- | --- |
| 11 | Live status | Compare a running event, a scheduled event, and a disconnected feed. Check whether the same dot or “Live” claim appears on all three. Bind existing states to evidence. Report a mark that has no truthful state. | 2.03 |
| 12 | Competing actions | Ask which action advances the immediate task. Separate “Preview,” “Save draft,” and “Send” by meaning. If several buttons still look equally final, report the conflict without changing variants. | 3.06 |
| 13 | Stacked dialogs | Map each overlay, its trigger, and what it commits. Does a secondary task such as picking guests need a second dialog, or could an existing picker complete it in context? Report avoidable stacking. Test Back, Escape, cancel, focus return, draft retention, and required confirmations one layer at a time. | 1.03 |
| 14 | Row targets | Test label, whitespace, and trailing affordance. Where the row already promises one action, make the intended hit area reliable. Keep independent menus, links, selection, checkboxes, and keyboard access. Never nest interactive controls. | 1.08 |
| 15 | Row feedback | Move across neighboring rows, focus by keyboard, and activate on touch. Check existing hover, focus, and pressed states correspond to the row that opens. Report missing visual feedback. Preserve access to actions without hover. | 3.05 |
| 16 | Loading continuity | Compare first frame, intermediate frames, and final content. A grid changing into list placeholders and then actual rows is two misleading previews. Use one coherent loading lifecycle per region, keep independent content usable, and avoid repeated announcements. Report a skeleton shape that needs redesign. | 1.10 |
| 17 | Layout stability | Delay images, fonts, and validation responses. Track the action under the pointer before and after arrival. Honor existing reserved space and stable identities. Report missing reservations that would require layout changes. | 1.07 |
| 18 | Duplicate feedback | Toggle rapidly. Does the changed switch already confirm the result while repeated toasts cover other controls? Prevent duplicate event handling. Preserve undo, failure, assistive feedback, and remote confirmation. Report any change to the visible notification pattern. | 4.02 |
| 19 | Exceptional status | Scan a list with one delayed item among routine ones. Can someone find the exception? Use precise existing status text, including the changed date if known. Report visual competition between badges. | 1.06 |
| 20 | Scrollbars | Compare short and overflowing lists, overlay and always-visible scrollbars, and nested scroll areas. Inspect lost width, covered prices, clipped corners, shifting columns, and the last reachable control. Repair focus or restoration bugs. Report gutter and styling changes. Never hide the scrollbar to conceal overflow. | 2.05 |

## Consistency within and across screens

| # | Inspect | Test and response | Source |
| --- | --- | --- | --- |
| 21 | Screen families | Compare sibling views at the same viewport and text size. Follow the header, first content line, row rhythm, navigation, and final action across tabs. Check labels and behavior too. Separate intentional differences from unexplained jumps. Report geometry, fix inconsistent meaning in scope. | 4.01 |
| 22 | Real precedents | Study how a successful flow in this product or a supplied reference handles the same decision. Compare action order, summary, cancellation, and exit. Borrow a proven behavior where compatible. Leave the product's look intact. | 1.09 |
| 23 | Second edit | Reread the complete flow after the first pass. Can a sentence, repeated status, or instruction disappear without losing a fact, a recovery path, or orientation? Check fit and accessibility before accepting a cut. | 1.05 |
| 24 | Equivalent controls | Compare every control for the same operation side by side. Four instant notification choices should agree on meaning, timing, feedback, and keyboard support. A setting requiring Save may legitimately differ. Reuse existing logic. Report inconsistent widgets without swapping them. | 2.10 |
| 25 | Date and number formats | Compare dates, currency, quantity, precision, and time zones within each column and its detail view. Reuse the locale formatter. Test ambiguous dates, negative amounts, missing values, and real zero. Preserve exact values. | 3.03 |
| 26 | Comparable amounts | Scan units, decimals, negative signs, and totals down the column. If mismatched precision hides a difference, use the existing formatting rules. Report misaligned figures. Do not pad with spaces or change the font. | 4.04 |
| 27 | Page width | Switch between short and long sibling pages. Compare the same shell and repeated targets. Is a width change intentional, caused by overflow, or caused by content arriving late? Report the exact transition and affected control. | 3.09 |
| 28 | Shared edges | Trace the leading edges of title, labels, fields, help, and final action, then compare the trailing edges of inputs, values, and actions. Check wrapping and right-to-left layouts. Fix incorrect label associations. Report offsets that confuse grouping. | 3.10 |
| 29 | Type roles | Compare equivalent headings, body text, captions, and values. Identify one-off sizes that imply a false hierarchy. Preserve the type scale and visual weights. Correct semantic levels only when appearance stays the same. | 2.07 |
| 30 | Nested corners | Compare outer curve, inset, and inner curve on cards, images, and buttons. Inspect clipping at every corner, including focus indicators. Report collisions or broken containment without assigning new radii. | 4.10 |

## Visual signals to inspect without restyling

| # | Inspect | Test and response | Source |
| --- | --- | --- | --- |
| 31 | Edge stripes | Compare selected, ordinary, and error rows. Does an accent imply a state the item lacks? Verify existing text and semantics convey real status. Preserve decorative borders. | 1.01 |
| 32 | Gradients and glows | Check text against the lightest and darkest areas and compare true focus with decorative glow. Report a specific readability or focus conflict. Keep intentional effects. | 2.01 |
| 33 | Emoji | Does an emoji stand in for an unnamed control or get announced twice? Restore the action's accessible name and suppress only redundant announcements. Keep the artwork. | 2.02 |
| 34 | Sparkles | Without guessing from the icon, can a person distinguish summarizing, rewriting, and sending? Label the actual operation in the existing slot. Preserve the symbol. | 3.02 |
| 35 | Color meaning | Compare repeated colors across statuses. Would the person still know what failed without hue? Use existing text and semantics for the true state. Report misleading color assignments or missing visible cues. | 3.04 |
| 36 | Borders and grouping | Follow group boundaries inward. Do nested frames imply a field is editable or separate a label from its value? Verify group names and control associations. Report confusing outlines. | 3.08 |
| 37 | Product imagery | Check whether an illustration, mock, or placeholder is presented as a real listing photo. Verify the asset's subject before changing captions or alternative text. Report a missing authentic asset. Never fabricate or swap it. | 3.01 |
| 38 | Grid backgrounds | Does a decorative grid resemble data, imply interactive alignment, or interfere with a chart or text? Report the affected element. A purposeful grid can stay. | 4.07 |
| 39 | Entrance effects | Compare first paint, fast scrolling, reduced motion, and script failure. Check if available content stays invisible or focus reaches something users cannot see. Repair blocked state logic when safe. Report motion changes. | 4.08 |
| 40 | Directional icons | Does an arrow imply a next step when the action commits immediately? Name the real consequence. Preserve meaningful navigation cues, directionality, and artwork. Report a contradictory icon. | 4.05 |

## Source key

Gokhan's *How to unslop your UI* series, [part 1](https://x.com/gkurttech/status/2136014514784989589), [part 2](https://x.com/gkurttech/status/2136422260567314558), [part 3](https://x.com/gkurttech/status/2137095387035128179), and [part 4](https://x.com/gkurttech/status/2137453999968153607). The examples and preservation rules adapt these lessons for work on existing products. The [task and state tests](interaction.md) apply ideas from [OpenAI's Intelligent UI article](https://openai.com/index/how-we-built-intelligent-ui/).
