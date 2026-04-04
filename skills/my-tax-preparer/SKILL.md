---
name: my-tax-preparer
description: Prepare Malaysia personal income tax workpapers from evidence that has already gone through profile refresh and discovery. Use when Codex needs to consume `taxpayer_profile.json`, `agent_artifacts/my_tax_interview.json`, and workspace documents such as EA or EC forms, payslips, receipts, insurance statements, MSS or BE-related files, then validate evidence, apply official rules, compute draft filing positions, map values to e-Filing fields, and write `agent_artifacts/my_tax_workpaper.json`.
---

# MY Tax Preparer

## Overview

Turn interview output plus repo evidence into a strict Malaysia tax workpaper. Compute only after profile refresh and discovery are already done.

## Workflow

1. Load `taxpayer_profile.json`, `agent_artifacts/my_tax_interview.json`, and the workspace evidence as prerequisites.
2. Validate the interviewer handoff, especially `filing_posture` and `financial_life_reconstruction`, against actual workspace evidence before computing anything.
3. Reconcile evidence, apply official rules, compute draft filing positions, and write `agent_artifacts/my_tax_workpaper.json`. See [references/reconciliation-and-computation.md](references/reconciliation-and-computation.md).
4. Validate and refine the interviewer handoff rather than rebuilding broad discovery from scratch.

## Source Discipline

- Do not rely on memory for current tax thresholds, relief limits, portal rules, filing deadlines, or eligibility criteria.
- Browse for up-to-date official guidance when a filing position depends on current rules.
- Prefer primary sources such as LHDN and other relevant official agencies.
- Use non-official Malaysian sources only for narrow procedural help, never for a material tax conclusion.
- Cite the source used for each important rule-based conclusion.
- Clearly label any inference that comes from the user's documents rather than an official rule.

## Scope Boundaries

- If the task is purely renaming or sorting files, switch to or recommend `$my-tax-file-organizer`.
- If the task is about profile refresh, missing-document detection, relief discovery, or ambiguity clarification, switch to or recommend `$my-tax-interviewer`.
- If the task is about turning a completed workpaper into a manual return-filling guide, switch to or recommend `$my-tax-return-mapper`.
- If facts are incomplete, keep them in the issue register instead of guessing.
- If completeness is unconfirmed or material ambiguities remain, keep the run status `incomplete`.
- If multiple YAs are detected in primary evidence, stop and refuse to process.

## Output Style

Write one JSON workpaper at `agent_artifacts/my_tax_workpaper.json` with:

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

Use `discovery` to carry forward the interviewer's posture and reconstruction, and use `fields`, `warnings`, and `questions_for_user` for the validated preparation outcome. Hand off to `$my-tax-return-mapper` when the user wants a form-ordered manual filling guide.
