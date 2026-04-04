---
name: my-tax-interviewer
description: Refresh taxpayer memory and run discovery for Malaysia personal income tax filing. Use when Codex needs to load or update `taxpayer_profile.json`, review what changed since the prior year of assessment, probe document completeness, infer likely relief buckets, identify missing documents, clarify ambiguous receipts or statements, batch unresolved user questions, and write `agent_artifacts/my_tax_interview.json` for `$my-tax-preparer`.
---

# MY Tax Interviewer

## Overview

Turn a taxpayer and a folder of tax documents into a discovery handoff. Refresh stable taxpayer memory, probe what may be missing, and surface ambiguity before any tax computation starts.

## Workflow

1. Load or build `taxpayer_profile.json`, verify what changed since the previous YA, and keep only stable plus recurring facts there. See [references/profile-and-refresh.md](references/profile-and-refresh.md).
2. Run a mandatory discovery pass before computation: infer filing posture, likely relief buckets, completeness, and missing or ambiguous evidence. See [references/discovery-and-intake.md](references/discovery-and-intake.md).
3. Produce the first-pass financial-life reconstruction for the YA.
4. Decide whether `$my-tax-preparer` can proceed.
5. Write `agent_artifacts/my_tax_interview.json` as the handoff for `$my-tax-preparer`.

## Scope Boundaries

- If the task is purely renaming or sorting files, switch to or recommend `$my-tax-file-organizer`.
- If the task is evidence-backed computation or field mapping, switch to or recommend `$my-tax-preparer`.
- Do not compute final field values here.

## Output Style

Write one JSON discovery artifact at `agent_artifacts/my_tax_interview.json` with:

- `status`
- `blocking_reasons`
- `preparer_can_proceed`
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
