# Smith-Atlas Budget Justification Assistant (SA-1013-V2)

**Turn a completed budget into a sponsor-ready justification in minutes, using your budget's exact figures.**

You've finished the budget. Now you need the narrative that explains it, and that usually means retyping numbers, chasing down details, and worrying that a figure got changed along the way. Attach your completed internal budget (.xlsx), and your statement of work if you have one, and get back a polished, sponsor-facing budget justification in Microsoft Word, with every question for the PI flagged as a numbered Word comment. No technical experience is needed.

Built for faculty Principal Investigators (PIs) who know their science but don't have time for this extra administrative burden, and for the departmental and central research administrators who support them.

## What it does

- **Uses your numbers, exactly.** Every figure comes straight from the budget, in the budget's own display format. Nothing is rounded, recalculated, or "fixed."
- **Reads your institution's budget workbook.** Internal budget templates differ from campus to campus. It works out each workbook's structure (its tabs, year columns, cost share columns, subtotals, and the formulas behind them) and ignores help text and old or hidden tabs that would mislead it.
- **Writes for the sponsor.** The draft reads as the institution's justification to the sponsor. It never mentions the internal budget, its tabs, or how the draft was prepared.
- **Covers every category.** Senior/key and other personnel (including academic, summer, calendar-year, and supplemental pay), fringe benefits, equipment, travel, participant support, other direct costs, subawards, tuition, F&A, total costs, and cost share, each with a clear table and total line.
- **Cites the cost principles you name.** Name 2 CFR Part 200, Subpart E, or FAR Subpart 31.2 in your request, and each heading where a section clearly applies gets that section in parentheses, for example **Travel (2 CFR 200.475)**. The reference identifies the section only; it never claims a cost meets it. These references come from the AI's general knowledge, so your office should confirm them before submission.
- **Checks the totals.** It compares the narrative's totals with the budget's Total Direct Costs, F&A, and Total Costs for every year and all years combined, including cost share, and flags any difference.
- **Flags what it can't fill in.** Missing information, reading uncertainty, budget–SOW mismatches, and totals that don't match each become a numbered Word comment attached to the exact phrase it concerns. No brackets or placeholders end up in the sponsor-facing text.
- **Fits your institution's style.** An optional `Budget Justification Template.md` sets your institution's name and office contact, default page limit, language, and font, your own section headings and order, preferred wording, and notes on reading your budget workbook. Without it, the assistant drafts in its standard format.
- **Follows sponsor guidance.** Upload the solicitation or sponsor instructions, and it follows the page limit and any required section order or headings.

## What it does not do

- **It does not review allowability or compliance.** It doesn't judge whether a cost is allowable, check rates, salaries, or thresholds against any policy or rate agreement, or cite any regulation other than the cost principle sections you ask for. Those questions go to your research administration office.
- **It does not invent content.** It never makes up a purpose for a cost or a role for a person. If the budget and statement of work don't say, it leaves that out and asks with a comment.
- **It does not change your budget.** It doesn't recalculate salaries, fringe, or F&A, and doesn't correct formulas. If its totals don't match yours, it keeps your figures and tells you.
- **It does not use outside sources for project facts.** Every figure, role, and purpose comes from the documents you provide. It doesn't rely on web searches or general memory for rates, rules, or facts about the project.
- **It does not include sensitive personal details.** Salaries appear as budgeted. Employee ID numbers, Social Security numbers, home addresses, and similar details never do, even if they're in the upload.
- **It does not make the final call.** Every justification is a draft for the PI and the research administration office to review. It doesn't submit anything to a sponsor or system.
- **It is not a hosted service.** It runs inside your own AI assistant subscription.

## What you'll need

- A subscription to an AI assistant that supports Agent Skills, with **code execution** turned on (the skill uses code to read the budget workbook and build the Word file). You are STRONGLY ENCOURAGED to obtain an ENTERPRISE-licensed tool with engineered controls or a contractual commitment not to use your documents to train your provider's models.
- The PI's completed internal budget as an Excel workbook (.xlsx) that has been opened and saved in Excel, so its formulas have calculated values.
- Optional: the statement of work, the sponsor's guidance or solicitation, and your institution's `Budget Justification Template.md`.

## What's included

- The Budget Justification Assistant skill (`smith-atlas-budget-justification-assistant`), in one installable package, as a `.skill` file and a matching `.zip`: the assistant's instructions, reference files on reading budgets, drafting, and output format, and two scripts that read the budget workbook and build the Word document with numbered comments
- An example `Budget Justification Template.md` to customize for your institution (optional)
- Setup-and-use documentation

---

Copyright 2026 Smith-Atlas LLC (SA-1013-V2). Licensed under the MIT License.
