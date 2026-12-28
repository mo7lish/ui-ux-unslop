---
name: ui-ux-unslop
description: Unslop an existing interface, flow, or UI copy. Review or fix generic wording, confusing actions, misleading feedback, inconsistent behavior, and lost input while preserving the visual design. Use for a full UX pass, a focused fix, or customer-facing strings.
license: MIT
---

# UI/UX Unslop

Keep the design intact. Make the next action clear, keep work in progress safe, and use the fewest words that preserve meaning.

## Choose the scope

- **Full pass.** For “unslop this screen” or a general UX audit, read [all 40 checks](references/checks.md), [task and state tests](references/interaction.md), and [copy examples](references/copy.md) before editing. Work through every check against the target. Internally distinguish verified, needs work, irrelevant, and unknown. A missing state is unknown until inspected. Do not dump the checklist into the reply.
- **Focused fix.** Trace the reported issue and its immediate consequences. Read the corresponding checks and the relevant reference. Leave unrelated copy, flows, and recovery instructions alone.
- **Copy only.** Read [copy examples](references/copy.md). Return final strings in the requested format, language, and order. Keep keys, variables, markup, plurals, escaping, and meaning. No commentary unless requested.
- **Review only** overrides editing in every scope. With a screenshot, describe only visible evidence. With code and a request to fix it, make the smallest effective changes. If no target is identifiable, ask for the screen, file, or text.

## Preserve the existing design

Take the supplied design as the baseline, including quirks that give it character. Record the current controls, their order and position, layout at relevant widths, and the visual states the product already uses. Compare matching states using available evidence.

Keep fonts, weights, sizes, colors, spacing, widths, breakpoints, density, borders, corners, shadows, gradients, imagery, icons, motion, and hierarchy. Leave styles, tokens, class lists, component variants, and shared defaults alone. No new library or design system. Preserve the product's voice.

A fix may change words, accessible semantics, event handling, or which **existing** state is shown when the underlying facts change. A failed save can use the existing error state. A misleading button can say what it actually does. Preserve business rules, permissions, consent, and intentional repeat actions.

Check indirect drift. A removed helper, swapped component, new disabled style, longer label, hidden icon, or missing wrapper can change the design without a stylesheet edit. If a change needs a new visual treatment, changes composition, or displaces another control, withhold that part. State the observed problem and smallest design decision needed. Finish independent fixes. A general request for polish never authorizes a redesign.

## Work from the user's task

1. **Find the decision.** Identify what the person needs to know, compare, change, or confirm. Trace the handler and data source. Compare a working sibling flow. Preserve intentional differences. Verify accepted types, missing values, and units before changing validation. Avoid assuming a control's label is true.
2. **Use the existing surface.** A readable value may suffice. For a comparison, use consistent units in existing rows. For a changing quantity, update the existing total from the same state. For a changed document, preserve the selected version and reading position. Never invent calculations, statuses, proof, or controls to make a screen seem useful.
3. **Test the transition.** Follow entry, action, waiting, success, failure, retry, and return where applicable. Delay a secondary result. Change a value before it arrives. Check the latest choice still wins. Keep working controls available independently of unrelated requests.
4. **Cut the words.** Read title, field, hint, action, and feedback together. Say each fact once. When an adjacent button names the remedy, the error can give just the constraint. Use language the customer would use. Preserve numbers, units, deadlines, fees, irreversible effects, and a real recovery path. Remove internal reasons, marketing filler, and explanations of obvious controls. Stop when deleting another word would change the decision.
5. **Prioritize consequences.** Fix misleading commitments, data loss, blocked access, and incorrect feedback first. Then address unnecessary effort and redundant words. Leave harmless stylistic preferences alone. A good screen may need zero edits.

## Verify before handing back

- Compare the diff against the baseline, including structure and unrelated strings. Exercise the original failure and a successful path with safe test data. Check pending repeat clicks, legitimate retries, and deliberate repeat actions when relevant. Avoid real purchases, sends, or deletions.
- With permitted rendering tools or supplied captures, compare identical data and states at narrow and wide widths. Check line breaks, adjacent targets, clipping, scroll, and long translations. Shorten or hold a risky string instead of resizing the UI. When rendering is unavailable, compare source and tests and disclose that visual fit remains unverified. Never claim pixel equality from a code diff.
- For reviews, give the highest-impact findings first. Aim for one line per issue with a location, observable effect, and precise fix. Separate any findings that require a design decision. For edits, state what changed, what was checked, and any material limitation. Use customer-readable language. Keep process notes, internal reasoning, scores, and source IDs out of the UI and the reply.
