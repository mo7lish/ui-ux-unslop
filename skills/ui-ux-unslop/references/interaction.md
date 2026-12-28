# Make the existing interface fit the task

Start with what the person is trying to decide. Watch for work the interface pushes onto them, such as memorizing values between tabs, doing arithmetic, rereading a long explanation, or repeating an input after refresh.

## Choose where the answer belongs

Use the smallest change the current design supports. If the required surface does not exist, report the missing capability and leave the design alone.

| The person needs to… | Try this in the existing UI | Test the result |
| --- | --- | --- |
| Find a fact | Put the answer in the existing value or status slot. “Pickup at 4 pm” can replace a paragraph about scheduling. | Can they act without opening another view? Verify date, zone, and exceptions. |
| Compare options | Match the attribute, basis, unit, precision, and time window across existing rows. Use the shared selection for both sides. | Compare two offers with different billing periods. Keep actual charges visible. Never imply monthly billing for an annual commitment. |
| See what changed | Use the existing diff or change summary. State the consequential change in the available summary field. | Switch between versions and return. Check the right objects, revision, selection, and scroll position survive. |
| Explore a value | Derive the output from the same input the control shows. Use the product's calculation and rounding rules. | Change quantity quickly, then set it to a boundary value. Total, unit, and selection must agree after responses settle. |
| Understand a relationship | Use existing chart labels, units, or captions to name the relevant relationship. Preserve an accessible text equivalent. | Compare the caption with the selected series. Check gaps, ties, and missing samples. A chart cannot establish a cause by itself. |
| Learn a sequence | Keep the current step and the next action clear using the existing stepper or instruction. | Go back, edit a step, then advance. Preserve valid answers and recheck dependent ones. |
| Commit an action | Put the consequence in the existing action and confirmation text. Keep preview, save, send, and publish distinct. | Follow the handler. Check what the recipient sees and when the action becomes irreversible using mocks. |

### When the design cannot express the answer

Two shipping quotes live on separate tabs. Both show price and date, but one price excludes handling. A safe improvement is to clarify what the prices include in their existing labels. If users still have to remember both quotes to compare them, flag that obstacle. A side-by-side view would be a separate design decision. Do not silently build one.

### Prefer defaults whose behavior is already proven

Inspect the nearest successful equivalent in the product. Compare the inputs, events, formatters, keyboard behavior, and native semantics. An existing date field may already handle local formats, focus return, and invalid input. Reuse its behavior where appearances match. Avoid parallel state, copied formatting rules, global changes, and custom controls for standard interactions. When an override is deliberately different, identify the user need before touching it.

## Test partial results and late responses

Sketch the dependencies of the action. Which data is required to act safely? Which data merely enriches the screen? Separate those two paths. A late avatar should not freeze a ready editor. A missing price may have to block payment.

| Scenario | Exercise | Expected result |
| --- | --- | --- |
| Slow secondary content | Hold back an image, recommendations, or history while the main record resolves. | Independent controls work as soon as their handlers and prerequisites are ready. Later content fills its existing space without moving a target. |
| First load vs refresh | Load once with no data, then refresh a populated view. | A coherent existing placeholder represents first load. Refresh preserves usable content, subject to privacy and freshness requirements. No false zero, empty state, or flash of stale data from another record. |
| Interaction before completion | Type, scroll, focus a field, or move a slider while another part loads. | Stable identities preserve draft, selection, position, and focus. A default initializes an untouched field once. It does not overwrite a user edit. |
| Out-of-order results | Start A, choose B, resolve B, then resolve or reject A. Repeat after navigating away. | Only the active request for the current item can change its result, error, or pending state. Data for a different item never leaks into the new view. |
| Partial failure | Fail only the optional request. Then fail a required one. | Keep completed work. Give recovery in the existing affected region. Prevent unsafe actions only while their own required data is missing. |
| Duplicate submission | Activate by pointer and Enter before the first request settles. Try once more after completion. | One in-flight operation per intent. Guard the actual action, including alternate entry points. Restore valid actions after failure or success. Preserve any intentional one-time rule. |
| Uncertain outcome | Simulate a timeout after the server may have committed the change. | Distinguish unknown from failed. Use an existing status check or safe recovery route before suggesting another payment, send, or booking. |
| Optimistic update | Change a setting twice, then fail the older request. | A stale failure never reverses a newer choice. Reconcile with authoritative state. Report an actual failure without claiming an unconfirmed save. |

### Worked flow

A customer changes pickup from Monday to Tuesday while store hours are still loading. Delivery options refresh and the first quote comes back last.

- The date field stays on Tuesday. Reject the old Monday quote even if its request finishes successfully.
- While a required Tuesday price is missing, use the existing pending state for checkout. Keep unrelated editing available.
- If store hours fail, retain the quote and draft. If the quote fails, retry that quote through the existing path. Preserve the selected date.
- If the real action opens a review page, “Review order” is accurate. If it commits the order, keep the actual payment consequence clear.

## Respect the host platform

- **Keyboard and pointer.** Tab to the first useful control. Verify visible focus with existing styles, Enter or Space as appropriate, Escape, menu return, and text selection. A row's own menu must never trigger row navigation.
- **Touch and native navigation.** Try the platform's Back action, dismissal gesture, and keyboard dismissal where supported. Unwind one layer, retain valid input, restore the opener, and preserve unsaved-change protection. Check the last action remains reachable with the software keyboard present.
- **Accessibility and localization.** Compare the visible label with the accessible name and announced state. Avoid duplicate announcements. Test zoom, larger text, reduced motion, long labels, and right-to-left content where supported. Report visual constraints rather than changing typography or spacing.

Use the project's existing tests, controlled data, and permitted tools. A screenshot can establish a clipped label. It cannot prove a retry works, that a metric is fabricated, or that a dialog traps focus.
