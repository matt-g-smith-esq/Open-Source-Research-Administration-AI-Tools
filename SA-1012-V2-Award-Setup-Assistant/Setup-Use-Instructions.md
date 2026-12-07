# Smith-Atlas Award Setup Assistant: Setup and Use Instructions

**Version SA-1012-V2**

## Contents

1. [About](#about)
2. [Using the assistant](#using-the-assistant)
3. [What you receive](#what-you-receive)
4. [One-time setup](#one-time-setup)
5. [Upgrading from SA-1012-V1](#upgrading-from-sa-1012-v1)
6. [Troubleshooting](#troubleshooting)

---

## About

| | |
|---|---|
| **Version** | SA-1012-V2 |
| **Release date** | December 7, 2026 |
| **Developer** | [Matt G. Smith](https://www.linkedin.com/in/mattgsmithesq/) |
| **Contact** | matt@smith-atlas.com |
| **Short description** | Extracts 52 award administration data elements from executed grants, cooperative agreements, contracts, subawards, subcontracts, and their amendments to support award setup or understanding the award as amended. Produces a cited abstract of the current terms and what each amendment changed, as a Word document, a system-neutral CSV file, or both. |
| **AI tool requirements** | Any AI tool that supports **Agent Skills** and has **code execution** and **file creation** enabled. Use your provider's most capable model. |
| **License** | MIT |

You are **strongly encouraged** to use an **enterprise-licensed** AI tool with engineered controls or a contractual commitment not to use your data to train your provider's models.

> **Reminder:** Every abstract is a draft prepared by generative AI. Verify every value against the cited source before entry into your research administration system or any other reliance. Your sponsored programs office and authorized officials hold binding authority.

---

## Using the assistant

1. **Open your AI assistant** named "Smith-Atlas Award Setup Assistant (SA-1012-V2)" and select your provider's most capable model.
2. **Attach the documents.** Upload the fully executed agreement and every amendment you want reflected, preferably as text-searchable PDFs. Keep the file names you want to see in the citations; the abstract cites each file by its exact name.
3. **Ask for the abstract.** Copy and paste this prompt, choosing the output format at the end:

   ```
   Please prepare a complete award abstract for setting up this award in our research administration system. Attached are the fully executed agreement and any amendments. If there are amendments, show the current conformed terms and what each amendment changed. Output format: [Word, CSV, or Both]
   ```

   If you leave out the format, you get Word. You can also ask in your own words, for example "Abstract this award as a CSV."
4. **Send the message** and wait while the assistant reads every page, extracts the 52 elements, and builds and checks the file(s). Long agreements with many amendments take a few minutes.
5. **Download the output** (see [What you receive](#what-you-receive)).
6. **Verify before entry.** Use the citations to check each value against the governing text, especially the values in Sections 1 through 3 that you will key into your system.
7. **Ask follow-up questions** in the same conversation, for example "What did Amendment 3 change?" or "Where is the carryforward language?" Answers are cited the same way. If an answer corrects the abstract, the assistant offers to reissue it.

**Another language:** ask for one (for example, "Output format: Word, in Spanish"). Narration, element labels, section headings, and summaries are translated. Names, numbers, dates, amounts, file names, and clause citations stay exactly as written in the documents. The CSV column headers and codes always stay in English so imports don't break.

---

## What you receive

| File | What it is |
|---|---|
| `Award_Setup_Assistant_<award number>.docx` | The reader-friendly abstract: a title, the list of source files, a three-column table (Data Element, Response, Citation) with a shaded header row for each of the nine sections, and a verification note. Landscape, with the column headers repeating on every page. Useful for manual award setup and for understanding the award as amended. |
| `Award_Setup_Assistant_<award number>.csv` | The same extraction as a flat data file: one header row and exactly 52 data rows, one per element, with stable element numbers, status codes (`stated`, `derived`, `not_stated`, `multiple_values`, `not_calculated`), normalized values (YYYY-MM-DD dates, plain-number amounts), the value as written, the citation, and the amendment history. Useful for middleware or imports into a research administration system for internal review before posting. |

**How to read the Response column**

- **No label:** the value comes only from the original agreement.
- **Labeled entries** ("Amendment 2: …", "Original: …"): the element was changed or added by an amendment. The first line is the current value; the earlier lines show how it developed.
- **Element 10** lists the date of every document.
- **Element 16** shows only the most recent funding action.
- **Element 17** shows the arithmetic behind the total awarded to date, with a citation for each amount.
- **N/A:** the documents don't state the element.
- **Several labeled values with no amendment between them:** the documents conflict. The assistant reports each value as stated and does not choose between them.

**The 52 elements, by section**

1. **Award Identification:** award or contract number(s), FAIN, prime award number, master agreement number, award type, payment structure, primary and originating sponsor, Assistance Listing.
2. **Key Dates:** execution or effective date of each document, project period, budget period.
3. **Financial Terms:** F&A rate and base, current award amount, total awarded to date, total anticipated amount, cost share, program income type.
4. **SOW Summary.**
5. **Spending Authority and Award Conditions:** governing terms and order of precedence, prior approval and rebudgeting, funding restrictions and special terms, human subjects and vertebrate animals, subcontracting and flow-downs, incremental funding and limitation of funds or cost.
6. **Invoicing, Payment, and Reporting:** invoicing and payment, final invoicing, annual and final financial reports, annual and final technical reports, invention reporting.
7. **Records, Audit, and Property:** record retention, audit and access to records, tangible property.
8. **Legal Terms: Information, Publication, and Rights:** confidentiality, information security, publication, procurement, intellectual property, representations and warranties.
9. **Legal Terms: Law, Risk, Compliance, and Termination:** governing law, venue, liability, indemnification, insurance, export control, termination for convenience, termination for default, lobbying.

---

## One-time setup

Setup takes about ten minutes. Menu names differ between AI tools, so look for the equivalent fields in yours.

### Step 1: Install the skill

Download **`smith-atlas-award-setup-assistant.skill`** (or the matching `.zip`) and add it in your AI tool's skills area. Do not unzip the file before uploading. The skill contains:

| File | Purpose |
|---|---|
| `SKILL.md` | The assistant's role, boundaries, and workflow |
| `references/process.md` | The 52 elements and their definitions, the extraction and amendment rules, the citation rules, and the Word and CSV specifications |
| `references/extraction-json.md` | The data format the assistant fills in for the build script |
| `scripts/build_abstract.py` | Builds and checks the Word and CSV files |
| `LICENSE.txt` | MIT License |

Make sure **code execution** and **file creation** are turned on in your AI tool, and that the skill is enabled for the assistant you create in Step 2.

### Step 2: Create the assistant

Create a dedicated assistant (called a Project, GPT, Gem, or agent, depending on your tool) and fill in these fields.

**Name**

```
Smith-Atlas Award Setup Assistant (SA-1012-V2)
```

If your tool limits names to 30 characters (Microsoft 365 Copilot agents do), use:

```
Award Setup Assistant V2
```

**Description** (add a link to your copy of these instructions where shown):

```
Extracts 52 award administration data elements from executed grants, cooperative agreements, contracts, subawards, and their amendments, with a citation for every value. Delivers a Word abstract, a system-neutral CSV file, or both. User Guide: [URL]
```

**Instructions** (recommended; this makes sure the skill handles every message in this assistant):

```
For every message in this assistant, use the smith-atlas-award-setup-assistant skill and follow its instructions.
```

**Conversation starter** (optional, if your tool supports them):

```
Please prepare a complete award abstract for setting up this award in our research administration system. Attached are the fully executed agreement and any amendments. If there are amendments, show the current conformed terms and what each amendment changed. Output format: Both
```

The assistant needs no Knowledge files.

### Step 3: Test it

Before your team relies on it, run it on an award your office has already set up and verified, ideally one with at least one amendment:

1. Ask for **Both** formats and confirm you receive a `.docx` and a `.csv`.
2. Open the Word file and spot-check 10 values against their citations, including the award number, project period, current amount, and total awarded to date.
3. Confirm an amended element (for example, a no-cost extension end date) shows the amendment first and the original last.
4. Open the CSV in a spreadsheet and confirm it has 52 data rows and that the values match the Word file.
5. Ask a follow-up question ("Where is the indemnification language?") and confirm the answer is cited.

---

## Upgrading from SA-1012-V1

- **Remove the V1 setup.** Delete the pasted `Loader.txt` instructions and the uploaded `Process.txt` Knowledge file, then follow [One-time setup](#one-time-setup). V2 needs no Knowledge files.
- **CSV imports keep working.**
  - The 15 CSV columns and element numbers 1-52 are unchanged.
  - Three things changed:
    - Element 6 and element 20 now carry slightly longer labels with more options.
    - Element 9's `value_type` is now `text`.
    - The Award Type option "Federal Other Transaction Authority Agreement" is now "Federal Other Transaction Agreement".
  - If your import maps by element number, nothing changes. If it maps by element name or by the old option text, update those mappings.
- **Other changes you'll see:**
  - An element added by an amendment now always shows its amendment label.
  - Conflicting values are labeled.
  - Long lists of incorporated clauses are listed in full instead of being squeezed into two sentences.

---

## Troubleshooting

| What you see | What to do |
|---|---|
| The assistant says it cannot run code or create files | Turn on code execution and file creation in your AI tool, and make sure the skill is enabled for this assistant. Without them, it gives the abstract in the chat and says that no file was created; element 17 then lists the amounts without a total. |
| It answers like a general-purpose assistant | Check that the Instructions field contains the line from Step 2 and that the skill is enabled for this assistant. |
| It says pages could not be read | The PDF is probably a scan without a text layer. Run OCR on it (or ask your sponsor for a text-searchable copy) and upload it again. |
| An element is N/A but you know the term exists | Ask "Where is [the term]?" in the same conversation. If the term is in a document you didn't upload (for example, terms incorporated by reference), upload it. The assistant reports only what the uploaded documents state. |
| It won't add a date or amount you gave it | By design, only values from the agreement documents appear. Enter that value yourself after review. |
| The reply stops partway through a chat table | Say "Continue." It resumes at the next element. |
| The skill upload is rejected | Upload the `.skill` or `.zip` exactly as downloaded, without unzipping it or renaming anything inside. |

---

© 2026 Smith-Atlas LLC (SA-1012-V2). Licensed under the MIT License.
