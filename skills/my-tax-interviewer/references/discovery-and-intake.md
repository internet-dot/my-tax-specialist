# Discovery And Intake

Use this reference for `my-tax-interviewer`: run the current-YA discovery pass and produce the first-pass handoff before computation starts.

## Goal

Given a taxpayer profile plus the workspace, discover what still needs to be clarified, infer the filing posture, and produce the first-pass year model before `$my-tax-preparer` computes anything.

## Inputs

Use:

- `taxpayer_profile.json`
- current workspace evidence in `income`, `investments`, `insurance`, `receipts`, `lhdn`, and `misc`
- user confirmations

Ignore `archive` unless the user explicitly asks.

## Discovery checklist

Own first-pass detection of:

- target YA candidate
- candidate form family
- resident or non-resident indicators
- taxpayer type signals
- business or side income triggers
- spouse or joint-assessment signals
- unusual-topic flags such as foreign income, crypto, CP500, or amendment context

Build a personalized checklist for likely categories such as:

- PRS
- insurance
- medical examination
- vaccination
- dental
- lifestyle or sports
- education
- donations or zakat
- parents or grandparents
- SOCSO or EIS
- foreign income or remittance
- crypto
- spouse or dependant-related items
- business or side income
- CP500 or amendment context

For each relevant category, check:

- whether it exists for this YA
- whether all supporting documents were uploaded
- whether companion evidence is needed

## Missing-document detection

Ask explicitly whether relevant documents still exist in:

- paper form
- email
- app portals
- provider portals
- other unsaved locations outside the repo

If completeness is not confirmed, keep the interview handoff incomplete.

## Preparer readiness

Set a minimal handoff state in `agent_artifacts/my_tax_interview.json`:

- `status`: `ready_for_preparer`, `incomplete`, or `blocked`
- `blocking_reasons`
- `preparer_can_proceed`

Use `blocked` when primary conditions prevent safe computation, such as:

- multiple YAs in primary evidence
- missing essential primary evidence
- unresolved taxpayer posture that prevents form-family selection

## Ambiguous-document handling

Separate unclear documents into three buckets:

- clearly claimable
- clearly not claimable
- potentially claimable with clarification

Use the third bucket when a document has a clear amount but an unclear purpose, generic label, or missing companion evidence.

Common triggers:

- `unallocated`
- `package`
- `consultation / medicines / lab fees etc`
- `corporate`
- `screening`
- `medical services`

For these items, ask what the service was for and what companion evidence exists, such as:

- medical report
- package breakdown
- invoice detail
- doctor note
- policy schedule
- portal screenshot
- provider statement or receipt

## Financial-life reconstruction

Own the first-pass year model and include:

- employment timeline
- income streams
- notable life or tax events
- recurring commitments relevant to the YA
- year-boundary notes
- current-YA versus contextual evidence distinctions

This reconstruction belongs in the interviewer artifact, not in the durable taxpayer profile.

## Interview artifact

Write `agent_artifacts/my_tax_interview.json` and include at least these top-level keys:

- `status`
- `blocking_reasons`
- `preparer_can_proceed`
- `jurisdiction`
- `target_year_of_assessment_candidate`
- `filing_posture`
- `taxpayer_profile_snapshot`
- `profile_delta_review`
- `financial_life_reconstruction`
- `candidate_relief_checklist`
- `completeness_confirmation`
- `missing_documents`
- `potentially_claimable_with_clarification`
- `questions_for_user`
- `warnings`
