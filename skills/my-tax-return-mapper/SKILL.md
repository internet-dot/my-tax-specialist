---
name: my-tax-return-mapper
description: Map a Malaysia personal income tax workpaper to the latest corresponding return form and produce a user-facing filling guide. Use when Codex needs to consume `agent_artifacts/my_tax_workpaper.json`, detect the current YA and form family, fetch the latest official LHDN or HASiL form guidance first, fall back to reputable popular Malaysian sources only when official form pages or layout are unavailable, preserve official field order, and write `agent_artifacts/my_tax_return_guide.json` in a table, checklist, or user-described format.
---

# MY Tax Return Mapper

## Overview

Turn a completed workpaper into a manual filing guide. Map the workpaper to the latest corresponding return form, preserve official field order, and present the guide in the user's preferred format without preparing values from scratch or submitting anything.

## Prerequisites

- `agent_artifacts/my_tax_workpaper.json` must already exist.
- Use the detected YA and form family from the workpaper.
- Ask for the presentation mode only if the user did not already specify it. Default to `table`.

## Workflow

1. Load `agent_artifacts/my_tax_workpaper.json` and use it as the source of truth for values, warnings, and unresolved questions.
2. Fetch the latest corresponding return form guidance and page structure. See [references/form-sourcing-and-detection.md](references/form-sourcing-and-detection.md).
3. Map the workpaper to the form in official field order and segment the guide by e-Form page. See [references/field-mapping-and-guide-output.md](references/field-mapping-and-guide-output.md).
4. Write `agent_artifacts/my_tax_return_guide.json` as the user-facing guide for manual entry.

## Source Discipline

- Prefer official LHDN or HASiL sources for the current form and explanatory guidance.
- If official form pages or layout are unavailable, use reputable popular Malaysian sources only for page order, field labels, and light field hints.
- Clearly distinguish non-official hints at the field level so the user can tell whether a page label, note, or entry cue came from an official or fallback source.
- Do not conclude material field meaning or tax treatment from non-official sources alone.
- Keep the workpaper as the source of truth for values and unresolved issues unless a newer official source shows the mapping is outdated.

## Presentation Modes

- `table`: segment the guide by e-Form page and present ordered fields in table-friendly rows.
- `checklist`: segment the guide by e-Form page and present ordered fields as a step-by-step checklist.
- `user_describe`: follow the user's requested structure as closely as possible, but still keep the artifact segmented by e-Form page and preserve official field order inside each page section.

## Scope Boundaries

- If the task is about preparing values, evidence reconciliation, or rule application, switch to or recommend `$my-tax-preparer`.
- If the task is about profile refresh, completeness checks, or ambiguity discovery, switch to or recommend `$my-tax-interviewer`.
- Do not prepare the workpaper, auto-fill the form, or submit anything to MyTax.

## Output Style

Write one JSON guide at `agent_artifacts/my_tax_return_guide.json` with:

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

Keep `pages` in the same order as the actual form pages, and keep each page's fields in official form order.
If a form field has no corresponding workpaper entry, still include it in the appropriate page with an explicit action that tells the user whether to leave it blank or review it before submission.
