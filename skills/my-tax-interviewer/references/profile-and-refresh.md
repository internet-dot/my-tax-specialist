# Profile And Refresh

Use this reference for `my-tax-interviewer`: load or build reusable taxpayer memory.

## Durable profile file

Keep one durable profile at the workspace root:

- `taxpayer_profile.json`

Store stable and recurring facts only. Do not store year-specific amounts, current-YA missing documents, ambiguous receipt notes, or final computed field values here.

## Profile contents

Keep sections for:

- taxpayer identity and tax identifiers
- residency and assessment baseline
- spouse and dependant baseline
- recurring tax-relevant commitments such as insurance policies or PRS accounts
- standing assumptions or caveats that should be reviewed every YA
- last reviewed YA and review date
- changes since previous YA

## Refresh workflow

1. Load `taxpayer_profile.json` if it exists.
2. Lay out the carried-forward profile to the user in compact form.
3. Verify what changed since the previous YA.
4. Update only changed profile facts.
5. Use the refreshed profile to drive the current-YA discovery checklist.

## Delta rules

- Treat missing prior profile as an instruction to build the initial profile from current evidence.
- Do not silently assume prior values still hold without verification.
- Keep spouse and dependants inside one primary taxpayer profile instead of creating multiple taxpayer profiles.
- If a fact is stable but still needs yearly confirmation, keep it in the profile with a note to verify each YA.
- Treat the profile as durable memory and `agent_artifacts/my_tax_interview.json` as the YA-specific discovery handoff.
