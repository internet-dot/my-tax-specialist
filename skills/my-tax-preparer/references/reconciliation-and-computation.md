# Reconciliation And Computation

Use this reference for `my-tax-preparer`: validate interview output, reconcile evidence, compute draft positions, and write one strict JSON workpaper.

## Evidence hierarchy

Prefer evidence in this order unless a stronger reason overrides it:

1. current primary filing documents
2. current supporting documents
3. user confirmations that resolve a document gap or ambiguity
4. archived or superseded documents used only as context

When sources disagree, explain why one source is primary and keep the disagreement in the issue register.

## Reconciliation states

Classify important facts and positions as:

- `Confirmed`
- `Provisional`
- `Conflicting`
- `Missing`

Use these states consistently across figures, relief positions, and field mapping.

## Reconciliation rules

- Treat `taxpayer_profile.json` plus `agent_artifacts/my_tax_interview.json` as required handoff artifacts.
- Do not silently re-run broad discovery unless the handoff is missing or clearly insufficient.
- Consume `filing_posture` and `financial_life_reconstruction` from the interviewer artifact, then validate them against the evidence before computing.
- Reconcile totals across EA or EC forms, payslips, statements, receipts, and user confirmations.
- Keep primary evidence distinct from contextual evidence.
- Flag duplicates, outdated files, wrong-year evidence, and superseded documents explicitly.
- If a user confirmation resolves a conflict, keep both the original document issue and the chosen interpretation visible.
- Do not finalize if the discovery gate shows missing uploads or unresolved category-level questions.
- If the interviewer status is `blocked`, refuse to compute.
- If the interviewer status is `incomplete`, compute only to the extent allowed while preserving incompleteness.

## Computation rules

- Compute draft filing positions only.
- Separate factual extraction, filing interpretation, and official rule basis.
- Verify current official rules only where the position depends on them.
- Keep draft positions distinct from blocked or unresolved items.
- Every relevant field must end in exactly one of: `value`, `blank_with_reason`, or `warning`.
- If only non-official sources support a material conclusion, do not conclude it.

## Workpaper contract

Write exactly one consolidated artifact:

`agent_artifacts/my_tax_workpaper.json`

Include these top-level sections:

- `jurisdiction`
- `target_year_of_assessment`
- `status`
- `taxpayer_profile_snapshot`
- `form_detection`
- `discovery`
- `official_sources`
- `repo_scan`
- `potentially_claimable_with_clarification`
- `fields`
- `warnings`
- `questions_for_user`
- `filing_reminders`

## Issue register

Track unresolved items separately from the computed positions:

- missing evidence
- conflicts
- provisional assumptions
- user confirmations needed
- blocked items that prevent finalization

Use `warnings` plus one batched `questions_for_user` checklist as the issue register surface.

## Discovery section

The `discovery` section is consumed from the interviewer handoff and should capture:

- profile review status
- candidate relief checklist
- completeness confirmation state
- missing-category prompts
- unresolved pre-computation blockers

## Interviewer disagreement handling

If evidence contradicts the interviewer handoff, keep both:

- the interviewer claim
- the validated preparer outcome

visible in the workpaper instead of silently replacing one with the other.

## Potentially claimable with clarification

For ambiguous-but-possibly-relevant documents, capture:

- file path or locator
- amount if visible
- why it may matter
- what clarification is needed
- what companion evidence would resolve it

## Flat artifact rules

Keep the run output flat at `agent_artifacts/my_tax_workpaper.json`.
Treat workspace-root `taxpayer_profile.json` as the durable source of taxpayer memory.
