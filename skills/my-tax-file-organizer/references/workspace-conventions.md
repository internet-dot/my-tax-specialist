# Workspace Conventions

Use this reference for a flat Malaysia personal tax filing workspace.

## Top-Level Folder Layout

Prefer these top-level folders:

- `income`: employment and other non-investment income documents such as payslips, EA or EC forms, bonus letters, and similar source documents
- `investments`: investment and rental source-system documents, such as dividend statements, brokerage records, rental agreements, and rental receipts
- `insurance`: policy documents, statements, letters, invoices, and payment proofs related to insurance
- `receipts`: general payment proofs and supporting receipts, including medical, lifestyle, vaccination, education, childcare, travel, donations, zakat, and similar documents whether or not they later become tax-relevant
- `lhdn`: LHDN submissions, tax drafts, acknowledgements, BE forms, and LHDN-origin correspondence
- `misc`: relevant supporting documents that do not fit the main categories cleanly, including EPF documents and other non-LHDN government papers when they matter for tax support
- `archive`: obsolete, superseded, or record-only documents that should be ignored by default

Keep the structure flat by default. Use informative filenames before adding subfolders, only introduce deeper nesting when the user asks or volume justifies it, and do not create empty folders.

## Naming Conventions

Infer the house style from nearby files first. Preserve the original file extension and do not convert images or other file types into `.pdf`.
Omit optional segments cleanly when the document does not support them.

### Insurance Documents

Read the PDF before renaming. Do not infer insurer, policy number, plan name, statement type, or receipt date from the download filename alone.

Use this generic filename pattern for insurance documents:

`{insurer} {type} - {policy number} - {plan name} - {yyyyMMdd}.{file extension}`

Rules:

- use the insurer name shown in the document
- use either the normalised statement type or `receipt` as `type`
- preserve the policy number, but remove obvious extraction separators when the canonical form is clear
- include `- {plan name}` only when clearly shown
- use the visible document date relevant to the document type in `yyyyMMdd`
- omit unknown optional parts cleanly and keep plan names readable

Examples:

- `AIA Premium Statement - 4345586A03 - A-LIFELINK 2 - 20250107.pdf`
- `AIA receipt - 4345586A03 - 20250107.pdf`

#### Insurance Receipts

- Extract the insurer name from the document.
- Extract the receipt issue date from visible `Date/Time` or equivalent receipt date field.
- Extract the policy number from the receipt body.
- Extract the plan name only if it is clearly available.

Use `receipt` as the `type` segment.

#### Insurance Statements and Letters

Read the PDF and identify:

- insurer name
- statement type
- policy number
- plan name, if clearly shown
- letter date, if needed as a fallback

Prefer the insurer's visible statement or letter date for the trailing date segment.

Normalise statement types when the document wording maps cleanly:

- `PREMIUM STATEMENT` -> `Premium Statement`
- `Financial Statement` or `investment-linked financial statement` -> `Financial Statement`
- `POLICY ANNIVERSARY STATEMENT` -> `Anniversary Statement`
- policy letters or notices addressed to the customer -> `Statement Letter`

If the wording does not map cleanly, use a readable statement type that matches the document as closely as possible. Preserve policy numbers, remove obvious layout separators when the canonical form is clear, keep valid prefixes such as `PB`, and prefer marketed plan names over coverage category text.

### Receipts

Use the merchant or provider name plus document type and visible date.

Common filename patterns:

- `{merchant} receipt - {yyyyMMdd}.{file extension}`
- `{provider} MC - {yyyyMMdd}.{file extension}`
- `{hospital or clinic} receipt - {yyyyMMdd}.{file extension}`
- `{organisation} donation receipt - {yyyyMMdd}.{file extension}`
- `{organisation} zakat receipt - {yyyyMMdd}.{file extension}`

Choose the most specific provider or organisation name visible in the document.

### Income

#### Payslips

Use the employer identifier already established in the workspace plus the payslip month-end or issue date in `yyyyMMdd` form.

`{employer identifier} - {yyyyMMdd}.{file extension}`

#### EA, EC, and Similar Income Forms

Prefer:

`{employer identifier} - {form type}.{file extension}`

Examples:

- `{employer identifier} - EA Form.pdf`
- `{employer identifier} - EC Form.pdf`
- `{employer identifier} - EA Form.jpg`

Use the visible form label from the document when it is clearly shown.

### Investments

Use this filename pattern:

`{source or platform} - {document type} - {yyyyMMdd}.{file extension}`

Rules:

- use the issuer, broker, bank, platform, property, or other source-system name first
- use a clear document type next
- use the visible statement, transaction, agreement, or receipt date in `yyyyMMdd`
- omit the trailing `- {yyyyMMdd}` when no reliable date is visible

Example filenames:

- `Maybank - Dividend Statement - 20250331.pdf`
- `Rakuten Trade - Contract Note - 20250402.pdf`
- `CGS International - Account Statement - 20251231.pdf`
- `Condominium ABC - Rental Agreement - 20250101.pdf`
- `Condominium ABC - Rental Receipt - 20250201.jpg`

### LHDN

Do not spend time standardising names here unless the user explicitly asks. These files are usually filing byproducts.

### Misc

Use `misc` only for relevant tax-supporting documents that do not fit the main categories cleanly. Do not try to standardise names here unless the user explicitly asks.

## Safety Rules

- Do not overwrite an existing file.
- Do not rename if key fields cannot be identified confidently.
- Stop and report conflicts instead of inventing a new filename.
- Ignore `archive` unless the user explicitly asks to work there.
- Clean up temporary OCR artifacts after finishing.
