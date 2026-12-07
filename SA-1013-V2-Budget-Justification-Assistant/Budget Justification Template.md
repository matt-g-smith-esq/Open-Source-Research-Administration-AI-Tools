# Budget Justification Template

*Example institution template for the Smith-Atlas Budget Justification Assistant (SA-1013-V2).*

## How to use this file

This file is **optional**. Without it, the assistant still drafts a complete budget justification in its standard format. Use it to make every draft match your institution's name, contacts, and house style.

1. Replace the example values below with your institution's. They are for "Example State University" and are only illustrations.
2. Delete any section or line you don't need. Anything you leave out or leave blank uses the assistant's default, shown in each section.
3. Keep the file name **`Budget Justification Template.md`** and add it to your assistant's **Knowledge** (project files). Don't add it to the skill package.

**What this file can't do.** It customizes the draft; it doesn't change the assistant's safeguards. The assistant won't use wording from this file that calls a cost allowable or compliant, cites a regulation, policy, or rate agreement, or leaves a placeholder in the sponsor-facing text. It uses its own wording instead and says so in its chat summary. Nothing in this file is used as a figure, role, or purpose for a particular project; those always come from the PI's budget and statement of work.

**What takes priority.** A page limit, language, or cost principles the PI states in the request, and any sponsor guidance the PI uploads, take priority over this file.

---

## 1. Institution and contacts

*Default: the institution named in the PI's budget; "your research administration office"; no email.*

- **Institution name:** Example State University
- **Research administration office:** Office of Sponsored Programs
- **Office email:** osp@example.edu

The office name and email appear at the end of the assistant's chat summary ("Questions? Contact ...") and wherever the assistant refers PIs for allowability or compliance questions. They don't appear in the justification itself.

## 2. Defaults

*Default: 2–3 pages; English; Arial.*

- **Default page limit:** 3 pages
- **Default output language:** English
- **Font:** Arial

The font must be one that's installed where your users open Word files (for example, Arial, Calibri, or Times New Roman).

## 3. Section headings and order

*Default: the assistant's standard headings, in this order: Salaries and Wages; Fringe Benefits; Equipment; Travel; Participant Support Costs; Other Direct Costs; Subawards; Tuition Remission; Rental Costs; Patient Care; Capital Expenditures; Total Direct Costs; Indirect Costs (F&A); Fee/Profit; Total Costs; Cost Share.*

List the headings in the order you want them. A category you don't list keeps its standard heading and place. Categories with no costs follow the assistant's usual rules: the first seven always appear (with a "$0" line when empty), and the rest appear only when they have costs.

Personnel (standard: Salaries and Wages)
Fringe Benefits
Other Direct Costs
Travel
Student Costs (Tuition Remission)
Subawards
Participant Support Costs
Capital Expenditures (Non-Equipment)
Capital Expenditures (Equipment $5,000+)
Total Direct Costs
Facilities and Administrative Costs (standard: Indirect Costs (F&A))
Total Costs
Cost Share
Fee (e.g., Award Fee, Fixed-Fee)

## 4. Preferred wording

*Default: the assistant's standard wording.*

Give wording only for the sections where your office prefers its own. Use [square brackets] for the details the assistant fills in from each budget. The assistant fills every bracket, or leaves that clause out and adds a Word comment; brackets never appear in the finished document.

**Opening paragraph:**
> [Institution] respectfully requests $[total costs] from [Sponsor] to support "[project title]" over [N] years, from [start date] through [end date]. This request includes $[total direct costs] in direct costs and $[F&A] in Facilities and Administrative (F&A) costs.

**Fringe benefits:**
> Fringe benefits are charged as direct costs at Example State University's fringe benefit rates for each employee classification. Rates by classification and year are shown in the table below.

**Facilities and Administrative (F&A) costs:**
> F&A costs are calculated at [rate]% of the [base, as the budget labels it] base.

**Escalation:**
> Salaries include an annual escalation of [rate]% beginning in Year 2.

*Note:* Don't add wording that names your negotiated rate agreement or any regulation, or that calls costs "allowable." The assistant won't use it. To have cost principle sections cited in the headings, the PI names them in the request (for example, "Cost principles: 2 CFR Part 200, Subpart E").

## 5. Notes for reading our budgets

*Default: none. The assistant works out each budget's structure from the workbook itself.*

A few short lines about your internal budget template help the assistant read it correctly. They are hints for reading, never rules for checking a budget.

- Our internal budget template is the "OSP Internal Budget Workbook." The main tab is "Budget"; travel detail is on the "Travel" tab.
- Columns labeled "ESU Match" are cost share.
- Effort is entered for Year 1 only; later years are escalated automatically.
- Summer salary rows use the summer fringe rate only.
- The "FY Rates" tab is reference only.
