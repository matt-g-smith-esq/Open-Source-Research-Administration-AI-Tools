# Smith-Atlas Award Setup Assistant (SA-1012-V2)

**Turn an executed award into a cited, ready-to-enter setup abstract.**

Executed grants and contracts scatter the terms needed for award setup across dozens of pages, exhibits, and amendments. The Award Setup Assistant reads the fully executed agreement your team uploads (a grant, cooperative agreement, contract, subaward, or subcontract, plus any amendments) and extracts the terms needed for post-award administration into a structured, traceable abstract: nine sections and 52 elements, from award numbers and project periods to F&A rates, reporting requirements, intellectual property, and termination provisions.

Built by an attorney and contracts professional for post-award research administrators, data entry specialists, and anyone who needs to understand an award as amended.

## What it does

- **Extracts 52 award setup elements** in a fixed order and with fixed labels, so every abstract looks the same and maps cleanly to your system's fields.
- **Cites every answer.** Each value shows the source file, printed page, electronic page, and section, so a reviewer can go straight to the governing text and verify it.
- **Shows the conformed agreement.** Each element shows its current value first, followed by every amendment that changed it, so your team sees the governing term and how it developed.
- **Says "N/A" when the agreement is silent.** It never fills a gap from general knowledge, an email, or another system.
- **Lets you choose the output:**
  - a **Word document** for review and manual setup;
  - a **system-neutral CSV file** for importing into any research administration system;
  - **both**, built from the same extraction so they always match.
- **Builds the files with a script.** The script lays out the abstract, adds up the awarded amounts, and checks the result before delivery: all 52 elements present, every citation pointing to a file you uploaded, and the CSV ready to import.
- **Answers follow-up questions** about the uploaded agreement ("What did Amendment 3 change?"), with a citation for every statement.

## What it does not do

- **It does not replace your judgment.** Every abstract is an AI-generated draft for a qualified person to review. Verify every value against the cited source before entering it into your system of record.
- **It does not enter data into your systems** or take any action on your behalf.
- **It does not give allowability determinations, negotiation positions, redlines, or opinions** on whether terms are favorable, and it does not resolve conflicting terms. It reports what the agreement says.
- **It does not answer what a regulation requires.** It abstracts agreement terms only.
- **It is not a hosted service.** It runs inside your own AI assistant subscription.

## What's new in V2

- **Delivered as a single installable skill.** No separate Loader or Process files to paste and upload.
- **A build-and-check script** for the Word and CSV files.
- **More options for two elements:**
  - Payment Structure adds fixed-amount, time-and-materials, and labor-hour.
  - Program Income adds cost sharing or matching.
- **Clearer rules for edge cases:**
  - execution versus effective dates;
  - amendments that state a revised total;
  - conflicting values;
  - long lists of incorporated clauses.

## What you'll need

- A subscription to an AI assistant that supports Agent Skills, with code execution and file creation enabled. You are STRONGLY ENCOURAGED to use an ENTERPRISE-licensed tool with engineered controls or a contractual commitment not to use your data to train your provider's models. Award documents may contain confidential, proprietary, export controlled, or personal information.
- The fully executed agreement and its amendments, preferably as text-searchable PDFs.

## What's included

- The Award Setup Assistant skill (`smith-atlas-award-setup-assistant`) as `.skill` and `.zip`. It contains the instructions, the 52-element process and output specifications, and the build-and-check script in one installable package.
- Setup and use documentation (`Setup-Use-Instructions.md`).

---

Copyright 2026 Smith-Atlas LLC (SA-1012-V2). Licensed under the MIT License.
