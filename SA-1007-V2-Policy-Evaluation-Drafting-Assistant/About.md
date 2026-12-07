# Smith-Atlas Policy Evaluation & Drafting Assistant (SA-1007-V2)

**See where your peers agree, decide where your institution stands, and get a draft policy on your own template.**

Writing or revising an institutional policy usually starts with hours of comparative reading: pulling peer and aspirational institutions' policies, working out where they agree and where they split, and then turning those choices into a draft that follows your institution's template and style. Upload the peer policies and get back a cited Word benchmarking report. Tell the assistant which direction to take on each policy element, and it records your choices and reasons in a decision record, then drafts the policy in Word on your institution's own template.

Built for central office staff in research administration, sponsored programs, and research compliance units.

## What it does

- **Benchmarks peer and aspirational policies in a Word report.** For each policy element, it shows the majority and minority views with counts ("2 of 3"), or marks the element as divergent when no view holds more than half. It also lists the institutions whose policies are silent. The counting and labeling are done by code, so ties and splits are always labeled the same way.
- **Cites every finding precisely.** Each view cites the file name, section, printed page, and PDF page. A component the source doesn't have is marked "not specified," never guessed.
- **Stops for your decision.** After the analysis it pauses and asks you to choose a direction for every element: the majority view, a minority view, one of the divergent approaches, or your own approach. It never drafts until you've chosen, and it never chooses for you.
- **Keeps a decision record.** Your choice on each element, and the reason you gave, are added to the report as an audit trail for committees and reviewers. Later changes appear in a revision history. Reasons you didn't give are recorded as "Not stated by the user"; the assistant never supplies them.
- **Screens against federal frameworks.** It flags peer approaches or choices that may conflict with 2 CFR Part 200 (Uniform Guidance), the FAR, or NSF and NIH terms, and leaves the decision to you.
- **Drafts on your template, in Word.** Give it your institution's Word policy template, and the draft reuses its fonts, heading styles, numbering, page setup, headers, and footers. Your writing guidance sets the style and plain-language rules. Anything institution-specific it wasn't told, such as an office name or an effective date, is a highlighted `[INSERT ...]` placeholder rather than an invention.
- **Handles revisions.** Change one element's direction later and it updates the decision record, keeps the earlier choice in the revision history, and redrafts, without rerunning the whole analysis.

## What it does not do

- **It does not make determinations.** The regulatory screen is analytical context, not a compliance determination, and every output is a draft. Your authorized officials, sponsored programs office, or counsel make the final calls.
- **It does not use outside sources for peer facts.** Everything it says about a peer comes from the documents you upload. It does not browse the web. For federal regulations it relies on its own knowledge, which may not include recent amendments, so it tells you to confirm the current text on the eCFR or the sponsor's site, and it uses any newer excerpts you upload instead.
- **It does not adopt or submit policies,** change records, or take any action outside the conversation.
- **It is not a hosted service.** It runs inside your own AI assistant subscription.

## What you'll need

- A subscription to an AI assistant that supports Agent Skills, with **code execution** turned on (the skill uses code to read the policies and build the Word files). You are STRONGLY ENCOURAGED to obtain an ENTERPRISE-licensed tool with engineered controls or a contractual commitment not to use your documents to train your provider's models.
- At least two peer or aspirational policies on the same topic, preferably as text-searchable PDFs.
- Recommended: your institution's policy template as a Word file, and any policy-writing guidance (style guide, plain-language rules, glossary).

## What's included

- The Policy Evaluation & Drafting skill (`smith-atlas-policy-evaluation-drafting`), in one installable package, as a `.skill` file and a matching `.zip`: the assistant's instructions, the process and output references (with a worked example), and scripts that extract page-marked text, inspect your template, and build the Word report and policy draft (standard Python only; nothing to install)
- Setup-and-use documentation

---

Copyright 2026 Smith-Atlas LLC (SA-1007-V2). Licensed under the MIT License.
