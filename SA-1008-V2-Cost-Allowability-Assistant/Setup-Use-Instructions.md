# Smith-Atlas Federal Cost Allowability Assistant: Setup and Use Instructions

**Version SA-1008-V2**

## Contents

1. [About](#about)
2. [Using the assistant](#using-the-assistant)
3. [What you receive](#what-you-receive)
4. [One-time setup](#one-time-setup)
5. [Conversation starters by organization type](#conversation-starters-by-organization-type)
6. [Troubleshooting](#troubleshooting)

---

## About

| | |
|---|---|
| **Version** | SA-1008-V2 |
| **Release date** | December 7, 2026 |
| **Developer** | [Matt G. Smith](https://www.linkedin.com/in/mattgsmithesq/) |
| **Contact** | matt@smith-atlas.com |
| **Short description** | A conversational aid that helps principal investigators and research administrators evaluate whether a cost may be charged to a federal award. It confirms the governing cost principles, walks through the allowability, allocability, and reasonableness of the cost, and points to specific provisions to support the user's decision. One assistant serves all federal sponsors. |
| **AI tool requirements** | Any AI tool that supports **Agent Skills**. **Web search or fetch** is strongly recommended so the assistant can verify provisions against official sources. Use your provider's most capable model. |
| **License** | MIT |

You are **strongly encouraged** to use an **enterprise-licensed** AI tool with engineered controls or a contractual commitment not to use your data to train your provider's models.

> **Reminder:** Every analysis is prepared by generative AI and is advisory only. Verify citations and figures before relying on them. Your sponsored programs office, contracting office, and authorized officials hold binding authority.

---

## Using the assistant

1. **Open your AI assistant** named "Smith-Atlas Federal Cost Allowability Assistant (SA-1008-V2)" and select your provider's most capable model.
2. **Click the conversation starter that matches your award**, for example "federal grant or cooperative agreement" or "federal contract." Each starter tells the assistant your organization type, award type, and the cost principles that govern. If none fits or you're not sure, use the "not sure" starter, and the assistant will ask two quick questions.
3. **Answer Step 1 of 2: sponsor and award terms.** Name the federal agency that funds the award (for a subaward, the prime sponsor and who issued your subaward). If you have the Notice of Award or award-specific terms on this kind of cost, upload or paste them. This is optional, but award terms can change the answer.
4. **Answer Step 2 of 2: your cost question.** Describe what the cost is, about how much it costs (and for a purchase, whether it was competitively bid), why the project needs it, when it was or will be incurred, and whether it's charged 100% to this award or split. For example:

   ```
   I want to buy a $12,000 freezer for my lab in the final months of the project. It's needed to store samples for the funded aims, it went out for competitive bids, and I'd charge 100% of it to this award.
   ```

   If your first message already has these details, the assistant skips the steps it doesn't need.
5. **Answer any follow-up questions.** The assistant asks only for facts that would change the answer, and says why each one matters.
6. **Review the analysis** (see [What you receive](#what-you-receive)), check the Assumptions and Basis lines, and ask follow-up questions in the same conversation. Then copy or export the output for your records.
7. **Talk to your sponsored programs or contracting office** about anything that remains unresolved. The assistant is advisory only and a person makes the decision.

**Tips**

- You can upload a sponsor guidance excerpt, an institutional policy, or the award terms at any point in the conversation.
- Ask for "more detail" or "the full reasoning" when you want more than one page.
- To direct the cost principles yourself, say so ("Use the FAR cost principles"). The assistant will follow you and note that the choice was user-directed.

---

## What you receive

Each analysis fits on one page (about 500 words or fewer) and follows this order:

| Section | What it contains |
|---|---|
| **Recommendation** | One or two sentences with the bottom line, framed as advice ("This appears allowable if…"), citing the controlling provision. |
| **Assumptions** | Only when needed: anything a reviewer should check, such as assumed cost principles, a conflict between the starter and the stated facts, a conclusion contingent on a policy the assistant hasn't seen, or the edition of the Uniform Guidance assumed when the award date is unknown. |
| **Analysis** | One paragraph that moves through the issue, the rule, the analysis, and the conclusion, with pinpoint citations (for example, 2 CFR 200.405(a) or FAR 31.201-4(b)) and the applicable Selected Item of Cost. |
| **Important Facts & Potential Risks / Alternative Pathways** | Only for gray areas and high audit-risk patterns: open risks, documentation to gather, and compliant alternatives. |
| **Basis** | The cost principles and edition applied, whether key provisions were verified online (with the source and date) or drawn from the AI's general knowledge, and any Knowledge files or uploads relied on. |
| **Disclaimer** | "Disclaimer: This analysis was prepared by generative AI and is advisory only." |

Out-of-scope questions receive a one-line redirect to your sponsored programs or contracting office.

---

## One-time setup

Setup takes about 20 minutes. Menu names differ between AI tools, so look for the equivalent fields in yours.

### Step 1: Install the skill

Download **`smith-atlas-cost-allowability.skill`** (or the matching `.zip`) and add it in your AI tool's skills area. Do not unzip the file before uploading. The skill contains:

| File | Purpose |
|---|---|
| `SKILL.md` | The assistant's role, sources, scope, boundaries, and overall workflow |
| `references/process.md` | The cost principles gate, editions and verification rules, source hierarchy, three-part test, issue-spotting checks, intake, and output format |
| `LICENSE.txt` | MIT License |

Turn on **web search or fetch** in your AI tool if it is available, and make sure the skill is enabled for the assistant you create in Step 2.

### Step 2: Create the assistant

Create a dedicated assistant (called a Project, GPT, Gem, or agent, depending on your tool) and fill in these fields.

**Name**

```
Smith-Atlas Federal Cost Allowability Assistant (SA-1008-V2)
```

If your tool limits names to 30 characters (Microsoft 365 Copilot agents do), use:

```
Cost Allowability Assistant V2
```

**Description** (add a link to your copy of these instructions where shown):

```
Helps PIs and research administrators evaluate whether a cost may be charged to a federal award: governing cost principles, the three-part test (allowable, allocable, reasonable), pinpoint citations, and issue spotting. Advisory only. User Guide: [URL]
```

**Instructions** (recommended; this makes sure the skill handles every message in this assistant):

```
For every message in this assistant, use the smith-atlas-cost-allowability skill and follow its instructions.
```

**Conversation starters:** add the starters for your organization type from [Conversation starters by organization type](#conversation-starters-by-organization-type). The starters do the work of the institutional settings: they tell the assistant your organization type, the award type, the governing cost principles, and your CAS status. If your tool doesn't support conversation starters, publish them in your user guide so users can copy and paste them.

### Step 3: Add optional Knowledge files

All Knowledge files are optional. Without them, the assistant relies on the AI model's general knowledge (verified online when web access is available) and on whatever users upload in the conversation. Add them in your assistant's Knowledge area (also called Project knowledge or Context).

> **Critical note:** The assistant recognizes these files by name. Use the naming patterns below exactly.

| Document | File name | When to add it |
|---|---|---|
| Research Terms and Conditions, Appendix A: Prior Approval Matrix | `RTC_PriorApprovalMatrix.pdf` | If your organization holds research awards from the agencies the matrix covers. Download it from the NSF Research Terms and Conditions page (https://www.nsf.gov/awards/terms-conditions/research). The federal-wide Research Terms and Conditions generally apply to awards issued before October 1, 2024; for later awards, the assistant applies the 2024 revision of 2 CFR Part 200 and the agency's current terms. |
| Institutional cost accounting practices | `CAS_Practices.pdf` | If your organization follows Cost Accounting Standards (for example, an institution of higher education with $50 million or more in federal awards under 2 CFR 200.419, or an organization with CAS-covered contracts) and has established practices more specific than the base cost principles. If you don't add it, the assistant applies the general rules and marks consistency conclusions as contingent. |
| Institutional policies | `Policy_N_ShortLabel.pdf` (for example `Policy_1_Travel.pdf`, `Policy_2_Compensation.pdf`) | If you want the assistant to apply your written policies where the cost principles defer to them, such as travel (2 CFR 200.475(b)) and compensation, including Institutional Base Salary and extra service pay (2 CFR 200.430). |

**CAS practices:** describe only where your established cost accounting practices are more specific than Subpart E to 2 CFR Part 200 or FAR Subpart 31.2; you don't need to repeat elements that match the general rules. Two examples: (1) general-purpose lab gloves are always treated as indirect costs; (2) lab-specific consumables above $X are treated as direct costs, and below that threshold as indirect costs.

**Policies:** upload only the relevant sections, not entire policy manuals, to keep responses fast. Number the files so they stay ordered, and use a short label so the assistant can cite the right one.

Sponsor guidance (for example, the NIH Grants Policy Statement or NSF's policy guide) is not added to Knowledge: the assistant serves all sponsors, and users name the sponsor and upload any sponsor excerpts in the conversation.

### Step 4: Test it

Before your team relies on it, run a few fact patterns your office has already decided, using each starter you set up:

1. **End-of-award equipment:** use the freezer example above. Confirm the assistant names allocability (2 CFR 200.405(a)) as the test at risk and offers alternatives.
2. **Cost transfer:** "Move a $3,000 supply charge from grant A to grant B; it was charged five months ago." Confirm it recognizes the cost transfer and asks about the reason and documentation.
3. **Direct charge of a normally indirect cost:** "Can I charge office supplies directly to my grant?" Confirm it raises direct vs. F&A treatment, and that it applies `CAS_Practices` if you added it.
4. **Travel:** "Can I fly business class to a conference in Europe on my grant?" Confirm it cites 2 CFR 200.475(e), mentions the Fly America Act and foreign travel approval, and applies your travel policy if you added it.
5. **Contract routing** (if you set up a contract starter): confirm it names the routing clause (for example, FAR 31.303) or FAR Subpart 31.2, as appropriate.
6. **Basis line:** confirm each answer states whether provisions were verified online or drawn from general knowledge.

---

## Conversation starters by organization type

Each starter has the same fields, which the assistant reads at the start of the conversation:

```
I need help determining whether a cost is allowable on this award.
Organization: <your organization's name> (<organization type>)
Award type: <federal financial assistance (grant or cooperative agreement) | federal procurement contract>
Cost principles: <the governing cost principles, from the table below>
CAS: <None | 2 CFR 200.419 applies | CAS-covered contract, modified coverage | CAS-covered contract, full coverage>
```

**Which cost principles apply**

| Organization | Federal financial assistance | Federal procurement contract |
|---|---|---|
| Institution of higher education | Uniform Guidance (Subpart E to 2 CFR Part 200) | Uniform Guidance (Subpart E to 2 CFR Part 200), applied through FAR 31.303 |
| State, local, or tribal government | Uniform Guidance (Subpart E to 2 CFR Part 200) | Uniform Guidance (Subpart E to 2 CFR Part 200), applied through FAR 31.603 |
| Nonprofit | Uniform Guidance (Subpart E to 2 CFR Part 200) | Uniform Guidance (Subpart E to 2 CFR Part 200), applied through FAR 31.703 |
| Nonprofit listed in Appendix VIII to 2 CFR Part 200 | FAR Subpart 31.2, through 2 CFR 200.401(c) | FAR Subpart 31.2 |
| For-profit organization | FAR Subpart 31.2, as directed by the awarding agency's regulations or award terms | FAR Subpart 31.2 |

**CAS line**

- **None:** your organization is not subject to Cost Accounting Standards for this award type.
- **2 CFR 200.419 applies:** institutions of higher education that received $50 million or more in federal awards in the most recently completed fiscal year. Use it on both the grant and contract starters.
- **CAS-covered contract, modified coverage / full coverage:** contract starters only, for organizations that hold CAS-covered contracts (coverage tiers at 48 CFR 9903.201-2). If coverage differs by contract, use "CAS-covered contract; coverage varies by contract," and the assistant will ask.

Replace the bracketed text, and keep the starters your organization needs. Most organizations need two or three.

### Institution of higher education

```
I need help determining whether a cost is allowable on this award.
Organization: [Example State University] (institution of higher education)
Award type: Federal financial assistance (grant or cooperative agreement)
Cost principles: Uniform Guidance (Subpart E to 2 CFR Part 200)
CAS: [None | 2 CFR 200.419 applies]
```

```
I need help determining whether a cost is allowable on this award.
Organization: [Example State University] (institution of higher education)
Award type: Federal procurement contract
Cost principles: Uniform Guidance (Subpart E to 2 CFR Part 200), applied through FAR 31.303
CAS: [None | 2 CFR 200.419 applies | CAS-covered contract]
```

### State, local, or tribal government

```
I need help determining whether a cost is allowable on this award.
Organization: [Example County] ([state | local | tribal] government)
Award type: Federal financial assistance (grant or cooperative agreement)
Cost principles: Uniform Guidance (Subpart E to 2 CFR Part 200)
CAS: None
```

```
I need help determining whether a cost is allowable on this award.
Organization: [Example County] ([state | local | tribal] government)
Award type: Federal procurement contract
Cost principles: Uniform Guidance (Subpart E to 2 CFR Part 200), applied through FAR 31.603
CAS: [None | CAS-covered contract, modified coverage | CAS-covered contract, full coverage]
```

### Nonprofit

```
I need help determining whether a cost is allowable on this award.
Organization: [Example Research Institute] (nonprofit)
Award type: Federal financial assistance (grant or cooperative agreement)
Cost principles: Uniform Guidance (Subpart E to 2 CFR Part 200)
CAS: None
```

```
I need help determining whether a cost is allowable on this award.
Organization: [Example Research Institute] (nonprofit)
Award type: Federal procurement contract
Cost principles: Uniform Guidance (Subpart E to 2 CFR Part 200), applied through FAR 31.703
CAS: [None | CAS-covered contract, modified coverage | CAS-covered contract, full coverage]
```

If your nonprofit is listed in Appendix VIII to 2 CFR Part 200, use "FAR Subpart 31.2, through 2 CFR 200.401(c)" on the financial assistance starter and "FAR Subpart 31.2" on the contract starter, and describe the organization as "nonprofit listed in Appendix VIII to 2 CFR Part 200."

### For-profit organization

```
I need help determining whether a cost is allowable on this award.
Organization: [Example Company, Inc.] (for-profit organization)
Award type: Federal financial assistance (grant or cooperative agreement)
Cost principles: FAR Subpart 31.2, as directed by the awarding agency's regulations or award terms
CAS: None
```

```
I need help determining whether a cost is allowable on this award.
Organization: [Example Company, Inc.] (for-profit organization)
Award type: Federal procurement contract
Cost principles: FAR Subpart 31.2
CAS: [None | CAS-covered contract, modified coverage | CAS-covered contract, full coverage]
```

### "Not sure" starter (any organization)

```
I need help determining whether a cost is allowable on this award, but I'm not sure which cost principles apply.
Organization: [Example State University] ([organization type])
```

The assistant then asks whether the award is a grant or cooperative agreement or a contract, and applies the table above.

---

## Troubleshooting

| What you see | What to do |
|---|---|
| It answers like a general-purpose assistant | Check that the Instructions field contains the line from Step 2 and that the skill is enabled for this assistant. |
| It asks which cost principles apply even though the user clicked a starter | Check that the starter includes the Organization, Award type, and Cost principles lines. |
| It flags a conflict between the starter and the cost principles | The starter's cost principles don't match its organization and award type. Correct the starter using the table above. |
| The Basis line says provisions came from general knowledge | Web search or fetch is off or unavailable. Turn it on if your tool allows, or verify the cited provisions yourself on eCFR (ecfr.gov) or acquisition.gov. |
| It doesn't apply your travel or compensation policy | Add the relevant policy sections to Knowledge using the `Policy_N_ShortLabel` naming pattern, or upload them in the conversation. |
| It marks a direct vs. indirect conclusion as contingent | Add `CAS_Practices.pdf` to Knowledge with your established practice for that cost type. |
| Its prior approval answer gives the general rule rather than the sponsor's matrix value | Add `RTC_PriorApprovalMatrix.pdf` to Knowledge, or turn on web access. For awards issued on or after October 1, 2024, the matrix generally no longer applies; upload the award terms instead. |
| The answer is longer than one page | Answers stay within one page unless the user asks for more depth. If it happens unprompted, start a new conversation and confirm the skill is enabled. |
| The skill upload is rejected | Upload the `.skill` or `.zip` exactly as downloaded, without unzipping it or renaming anything inside. |

---

© 2026 Smith-Atlas LLC (SA-1008-V2). Licensed under the MIT License.
