# Form Sourcing And Detection

Use this reference for `my-tax-return-mapper`: determine which current return form to map and how to source its latest structure.

## Inputs

Use:

- `agent_artifacts/my_tax_workpaper.json`
- official LHDN or HASiL form guidance for the detected YA and form family

## Current-form rule

- Support only the form family detected in the current workpaper run.
- Use the workpaper's YA and form detection as the starting point.
- If the workpaper is blocked or the form family is unresolved, do not map the return guide.

## Source priority

Use sources in this order:

1. official LHDN or HASiL pages, notes, and explanatory materials
2. reputable popular Malaysian sources only when official form pages or layout are unavailable

If a newer official source conflicts with saved local materials or fallback sources, the latest official source wins.

## Fallback limits

When official form pages or layout are unavailable, fallback sources may help with:

- page order
- field labels
- light field hints

Fallback sources must not be the only basis for:

- tax treatment
- field eligibility
- material filing meaning

When fallback help is used for a field, page, or note:

- record the fallback source in `fallback_sources`
- mark the affected field guidance as fallback-derived
- keep any material interpretation anchored to the workpaper plus official guidance, or flag the field for `review`

## Mapping preconditions

Before mapping:

- confirm the workpaper has a current YA
- confirm the workpaper has a usable form detection result
- confirm whether the guide should use `table`, `checklist`, or `user_describe`

If any of these are missing, ask or warn before continuing.
