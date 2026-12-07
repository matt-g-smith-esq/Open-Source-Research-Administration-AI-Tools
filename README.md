# Smith-Atlas LLC — Open-Source AI Tools for Contracting, Compliance, and Research Administration

This repository holds free, open-source AI tools from [Smith-Atlas LLC](https://www.smith-atlas.com). They're built for the people who handle regulatory, compliance, and contracting work every day: attorneys, contract managers, procurement offices, sponsored programs offices, and research administrators.

An attorney and research administrator with years of experience in commercial contracting and research administration designed each tool. They're released under the [MIT License](LICENSE), so you can use, adapt, and build on them for free.

Every tool is packaged as an **Agent Skill**: you install it in an AI assistant you already pay for, and it runs inside that subscription. There's no hosted service and no new software to buy.

## Why these tools are here

AI tools should be within reach of organizations of every size and budget. Right now, teams face two big hurdles. Enterprise software is expensive: niche tools such as contract negotiation software easily cost $1,800–$3,600 per user per year. And people need preparation before their work can change.

This repository is one of our efforts to widen AI access and make it more equitable. At Smith-Atlas, we help organizations not only get access to AI but adopt it successfully. Through careful implementation, workflow design, training, and change management, we help teams make a good tool a natural part of how they work.

If you'd like help putting any of these tools to work, or building something new, see [Need help?](#need-help) below.

## The tools

| Tool | What it does | You give it | You get back |
| --- | --- | --- | --- |
| [**SA-1006-V2 Agent Generator**](SA-1006-V2-Agent-Generator-Assistant) | Interviews you about your work and builds your own custom AI assistant, with guardrails matched to your field and organization. No prompt-writing experience needed. | Answers to a short interview, plus any SOPs, policies, or existing prompts you have | An installable Agent Skill (`.zip`) and a setup and user guide for your team |
| [**SA-1007-V2 Policy Evaluation & Drafting Assistant**](SA-1007-V2-Policy-Evaluation-Drafting-Assistant) | Benchmarks peer and aspirational institutions' policies with precise citations, records your decision on each policy element, and drafts your policy on your own template. Screens against 2 CFR Part 200, the FAR, and NSF/NIH terms. | Two or more peer policies on the same topic; your Word policy template | A cited Word benchmarking report with a decision record, and a Word policy draft |
| [**SA-1008-V2 Federal Cost Allowability Assistant**](SA-1008-V2-Cost-Allowability-Assistant) | Answers "can I charge this to my award?" by confirming the governing cost principles and running the allowable / allocable / reasonable test, with subsection-level citations and the edition relied on. | A question about a cost, the sponsor, and any award terms | A one-page recommendation with reasoning, risks, and citations |
| [**SA-1009-V2 Contract Redline Direct**](SA-1009-V2-Contract-Redline-Direct) | Reviews a Word contract against a playbook you choose and returns your own file with native tracked changes and margin comments. Anything it can't apply safely becomes an "ACTION NEEDED" comment with the full suggested language. | A contract as a Word (`.docx`) file; playbooks kept in the assistant's Knowledge | Your contract with native Word tracked changes and comments |
| [**SA-1011-V2 Solicitation Navigator**](SA-1011-V2-Solicitation%20Navigator) | Gives a preliminary Gift v. Sponsored Project classification, then extracts a funding solicitation's requirements, amendments included, into a fixed 39-element table. Each answer cites the source file, printed page, PDF page, and section. | A solicitation (RFP, NOFO, FOA, or BAA) and its amendments | A classification and a cited 39-element requirements guide |
| [**SA-1012-V2 Award Setup Assistant**](SA-1012-V2-Award-Setup-Assistant) | Extracts 52 award administration elements from executed grants, cooperative agreements, contracts, subawards, and their amendments. Each element shows the current value and every amendment that changed it. | The fully executed agreement and its amendments | A cited award abstract as a Word document, a system-neutral CSV, or both |
| [**SA-1013-V2 Budget Justification Assistant**](SA-1013-V2-Budget-Justification-Assistant) | Turns a PI's completed internal budget into a sponsor-ready budget justification using the budget's exact figures. Missing or unclear information is flagged as numbered Word comments. | A completed budget (`.xlsx`), and the statement of work and sponsor guidance if available | A budget justification in Word, with comments for the PI |

## What's in each folder

Every tool folder follows the same pattern:

| File | What it is |
| --- | --- |
| `About.md` | What the tool does, what it doesn't do, and what you'll need. Start here. |
| `Setup-Use-Instructions.md` | One-time setup, step-by-step use, how to read the output, and troubleshooting. |
| `smith-atlas-<tool>.skill` and `smith-atlas-<tool>.zip` | The installable Agent Skill. The two files are identical; use whichever your AI tool accepts. **Don't unzip it before uploading.** |

Some tools include extra files:

- **SA-1009-V2 Contract Redline Direct** includes two sets of sample playbooks as Markdown files:
  - [`Contract-Playbooks-Company/`](SA-1009-V2-Contract-Redline-Direct/Contract-Playbooks-Company): general services, SaaS, and software services purchases; mutual NDAs; and revenue research and services contracts.
  - [`Contract-Playbooks-Public-University/`](SA-1009-V2-Contract-Redline-Direct/Contract-Playbooks-Public-University): purchases of goods, SaaS, and services with sponsored project funds; mutual NDAs; and revenue sponsored research agreements.
- **SA-1013-V2 Budget Justification Assistant** includes an optional, example [`Budget Justification Template.md`](SA-1013-V2-Budget-Justification-Assistant/Budget%20Justification%20Template.md) for setting your institution's name, contacts, page limit, font, and section headings.

## What you'll need

All of the tools need an AI assistant that supports **Agent Skills**. Some also need code execution, file creation, or web access turned on. Use your provider's most capable model.

| Tool | Code execution | File creation | Knowledge files | Setup time |
| --- | --- | --- | --- | --- |
| SA-1006-V2 Agent Generator | Required | Required | None | About 10 min |
| SA-1007-V2 Policy Evaluation & Drafting | Required | — | Recommended: your Word policy template (`Template_*.docx`) and writing guides (`Guide_*`) | About 15 min |
| SA-1008-V2 Cost Allowability | — | — | Optional: Prior Approval Matrix, CAS practices, institutional policies. Web search or fetch strongly recommended. | About 20 min |
| SA-1009-V2 Contract Redline Direct | Required | Required | Required: your `Rules_*.md` playbooks | About 10 min |
| SA-1011-V2 Solicitation Navigator | Required by some tools, including Claude, for skills to run | — | None (leave empty) | About 10 min |
| SA-1012-V2 Award Setup | Required | Required | None | About 10 min |
| SA-1013-V2 Budget Justification | Required | — | Optional: `Budget Justification Template.md` | About 10 min |

**Protect your data.** You are strongly encouraged to use an **enterprise-licensed** AI tool with engineered controls, or one with a contractual commitment not to train on your content, before uploading contracts, awards, budgets, or other sensitive documents.

## Getting started

Setup works the same way for every tool. Menu names differ between AI tools, so look for the equivalent fields in yours.

1. **Pick a tool** and read its `About.md`.
2. **Install the skill.** Download the `.skill` file (or the matching `.zip`) and add it in your AI tool's skills area, without unzipping it.
3. **Turn on what the tool needs:** code execution, file creation, or web search, as shown in the table above.
4. **Create a dedicated assistant** (called a Project, GPT, Gem, or agent, depending on your tool). Paste in the Name, Description, Instructions, and any conversation starters given in the tool's `Setup-Use-Instructions.md`, and make sure the skill is enabled for that assistant.
5. **Add Knowledge files** if the tool uses them, such as playbooks, templates, or institutional policies.
6. **Test it** with the checks in the setup guide before your team relies on it.

## How they're built

The tools share a few design principles:

- **The human makes the final call.** Every tool keeps a qualified person in the loop and says so in its output. None of them approve, sign, submit, or decide anything on their own.
- **Answers you can check.** Wherever a tool relies on a source, it cites it precisely (the regulation subsection, the solicitation page, the playbook rule) so you can verify it quickly.
- **No guessing.** When a document is silent, the tools say so ("Not specified," "N/A," or a comment for the PI) instead of filling the gap with a typical value.
- **Your rules, not generic ones.** Contract tools enforce the positions in *your* playbook. Policy, award, and budget tools work from the documents *you* provide.
- **Works with the AI you already have.** Each tool is an Agent Skill you install in an AI assistant that supports them. There's no new subscription to buy.
- **Real files, checked by code.** Where a tool produces Word or CSV files, scripts inside the skill build them and check the result before delivery. Examples include tracked changes that reproduce your original exactly when rejected, totals matched against your budget, and every citation pointing to a file you uploaded.
- **Efficient by design.** Instructions are written to keep token usage down, and with it cost and energy use.

## Important

- **These tools do not provide legal advice**, and using them does not create an attorney-client relationship. All output is AI-generated and must be reviewed by a qualified professional before you rely on it.
- **Included playbooks and templates are starting points.** The sample contract playbooks are written for an Idaho-based company and a State of Idaho public university. Review and adapt them with your own counsel and subject matter experts, for your organization's positions, risk tolerance, and governing law, before use.
- **Regulatory references may not be current.** Where a tool relies on the AI model's general knowledge of regulations, it says so. Confirm current text on the eCFR, acquisition.gov, or the sponsor's site.
- **Provided as is.** Under the MIT License, these tools are provided without warranty of any kind.

## Need help?

Smith-Atlas works with organizations to put AI tools to work, including these:

- **Implementation:** setting up and configuring these tools in your environment, adapting playbooks and instructions to your organization's positions, and fitting them into your existing workflows.
- **Custom AI tools:** building new tools for your own workflows, such as policy drafting, RFP development and response, contract data extraction, transactional auditing, and more.
- **Adoption and change management:** consultations, workshops, and training that build AI literacy and help teams, including skeptical ones, actually use the tools.

Visit **[www.smith-atlas.com](https://www.smith-atlas.com)** to learn more or to book a free 15-minute discovery session. You can contact us directly at **matt@smith-atlas.com** or **gigi@smith-atlas.com**.

## License

Copyright 2026 Smith-Atlas LLC. Licensed under the [MIT License](LICENSE). See the [NOTICE](NOTICE) file for attribution. If you build on these tools, we'd love to hear about it.
