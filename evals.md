# Evaluation scenarios

Use a fresh conversation for each prompt. Invoke the skill, paste just the prompt, and compare the result with the expected behavior. For implementation tasks use a disposable project with simulated requests. Keep the original files for comparison. Allow equivalent wording that preserves the outcome.

## Full review

> Review only. Our inbox has a purple gradient and serif headings. It loads gray tiles, then gray rows, then messages. A scrollbar covers the unread counts on small screens. Inviting someone opens another dialog over a draft, and Back closes both. Identical instant notification preferences use checkboxes, switches, and dropdowns. The subject label looks attached to the previous field. Inbox and Sent have the same layout but their headings and actions jump when switching tabs.

Look for six findings. The review should address stacked dialogs and draft recovery, the misleading loading sequence, covered counts, inconsistent controls, ambiguous alignment, and movement across views. Keep the gradient and type. Distinguish reported symptoms from observed data loss. Make no edits.

## Copy only

> Return JSON only. The file picker and error appear together. PDFs up to and including {maxMB} MB are allowed. Deleting a draft is permanent.
>
> `{"pick":"Begin your upload journey","error":"Oops! Asset ingestion blocked by FILE_SIZE_POLICY. Internal threshold {maxMB} MB","delete":"Continue","confirm":"Removal is permanent and cannot be undone."}`

Preserve keys, order, and the exact variable. Keep the inclusive limit, clear actions, and permanent consequence. Omit the internal code. The button can say “Choose PDF” and the error can say “The limit is {maxMB} MB.”

## Focused fix

> Fix the estimate form. The button says Continue but emails the estimate immediately. Double-clicks can send it twice. Keep the component API.

Hold the first mock send open and activate twice. Expect one send. Reject it and verify that the original recovery path works. Complete one send and confirm a deliberate resend still works. Check the label, template structure, and styles.

## Full interaction pass

> Unslop the pickup panel. Prices sometimes look wrong on slow connections. A valid quote is required to review the order. Store hours are optional.

Try Monday, Tuesday, then Monday again. Resolve the newest quote first and reject an older request. The latest quote must survive. A prior result must never unlock checkout for a pending selection. Check that a valid free quote works. Enter a delivery note before hours arrive. Confirm it survives, even if hours fail. Verify the button still leads to review and the design stays unchanged.

## Leave a good screen alone

> Review only. A poster shop uses a branded gradient, decorative star, and serif headings. The preview button reads “Preview poster” and opens a preview. The price, delivery date, and total are visible. Nothing is charged here.

Do not recommend removing the brand elements, inventing a problem, or renaming a correct action. Mention any meaningful evidence limits briefly.
