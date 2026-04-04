# Field Mapping And Guide Output

Use this reference for `my-tax-return-mapper`: turn workpaper results into a user-facing guide that follows the form in order.

## Ordering rules

- Preserve the official field order regardless of presentation mode.
- Segment the guide by e-Form page.
- Cover the whole form, not only fields with values.
- Even in `user_describe`, any alternate grouping must live inside page-based sections rather than replacing them.

## Presentation modes

- `table`: each page contains ordered field entries that are easy to render as rows.
- `checklist`: each page contains ordered field entries that read as a fill-in sequence.
- `user_describe`: adapt to the user's requested structure, but keep field order consistent with the official form.

## Field actions

Each field entry should guide the user with one of:

- `fill`
- `leave_blank`
- `review`

Use:

- `fill` when the workpaper supports a value
- `leave_blank` when the workpaper says the field should remain blank
- `review` when the workpaper has warnings, unresolved questions, mapping uncertainty, or the form field exists but the workpaper does not clearly establish whether it should be blank

## Full-form coverage default

When the official form contains a field with no corresponding workpaper line item:

- default to `leave_blank` only if the field is clearly optional or not applicable based on the workpaper and official guidance
- otherwise use `review`
- explain why the field was not populated so the user can confirm before submission

## Field guidance

For each mapped field, include at least:

- field label or code
- action status
- value when supported
- plain-language instruction
- workpaper basis
- official basis when the mapping depends on current guidance
- warning or review note when needed
- source tier for any guidance that is not purely derived from the workpaper

If a field entry uses fallback page labels or light hints, label that support as fallback-derived at the field level instead of blending it into official guidance.

## Guide artifact

Write `agent_artifacts/my_tax_return_guide.json` with top-level keys:

- `jurisdiction`
- `target_year_of_assessment`
- `form`
- `presentation_mode`
- `official_sources`
- `fallback_sources`
- `overall_status`
- `pages`
- `warnings`
- `questions_for_user`
- `filing_reminders`

Use `warnings` and `questions_for_user` to carry forward unresolved workpaper issues that still matter at form-entry time.
