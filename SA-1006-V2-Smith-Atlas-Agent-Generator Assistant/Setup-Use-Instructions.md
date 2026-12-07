# Smith-Atlas Agent Generator: Setup and Use Instructions

**Version SA-1006-V2**

## Contents

1. [About](#about)
2. [Using the assistant](#using-the-assistant)
3. [What you receive](#what-you-receive)
4. [One-time setup](#one-time-setup)
5. [Updating an assistant you built](#updating-an-assistant-you-built)
6. [Troubleshooting](#troubleshooting)

---

## About

| | |
|---|---|
| **Version** | SA-1006-V2 |
| **Release date** | December 6, 2026 |
| **Developer** | [Matt G. Smith](https://www.linkedin.com/in/mattgsmithesq/) |
| **Contact** | matt@smith-atlas.com |
| **Short description** | An AI assistant that interviews you about the custom assistant you want and builds it for you as an installable Agent Skill (.zip), with its own setup and user guide. |
| **AI tool requirements** | Any AI tool that supports **Agent Skills** and has **code execution** and **file creation** enabled. Use your provider's most capable model. The assistants it builds need only Agent Skills support. |
| **License** | MIT |

You are **strongly encouraged** to use an **enterprise-licensed** AI tool with engineered controls or a contractual commitment not to use your data to train your provider's models.

> **Reminder:** The assistants this tool builds produce AI-generated output. Every one is designed to offer drafts and analysis for a qualified person to review and decide on. Test each assistant (its guide includes five quick tests) and review its instructions before your team relies on it.

---

## Using the assistant

1. **Open your AI assistant** named "Smith-Atlas Agent Generator (SA-1006-V2)" and select your provider's most capable model.
2. **Start the interview.** Type:

   ```
   Start the interview.
   ```

   You can type it in any language; the interview continues in that language. You can also start by describing the assistant you want, or by attaching an existing prompt you'd like to convert (see step 6).
3. **Answer the set-up questions.** The first message asks four quick questions with menus: your domain, your organization, the assistant's main job, and whether you'd like **Quick** mode (recommended: the generator drafts and you correct) or **Guided** mode (one question at a time). You can answer all four in one line, for example "1, 1 large, Answer questions, Quick".
4. **Describe the assistant and attach what you have.** Say what it should accomplish, for whom, how it should sound, and what it must never do. Attach anything useful: SOPs, policies, an existing prompt, examples of good and bad output. The more you give it here, the fewer questions it asks later.
5. **Review the plan and the example.** The generator shows a one-page plan and marks each item as something you said, something it found in your files, or a suggestion. Then it drafts a teaching example (a strong response and one to avoid), suggests a name, and asks for the output language. Correct anything, or reply "Build it" to accept everything as shown. You can change any earlier answer at any time.
6. **Other ways to start:**
   - **Convert an existing assistant.** Attach or paste its instructions, including SA-1006-V1 `Loader.txt` and `Process.txt` files. The generator maps them into the new format, adds the safeguards they were missing, and asks only about the gaps.
   - **Update one you built.** Say "Update my assistant" and attach its `.zip` (see [Updating an assistant you built](#updating-an-assistant-you-built)).
7. **Download your two files** (see [What you receive](#what-you-receive)) and follow the new assistant's own guide to set it up.

---

## What you receive

| File | What it is |
|---|---|
| `<assistant-name>.zip` | The new assistant as an installable Agent Skill. Its `SKILL.md` holds the complete instructions; `assets/spec.json` keeps your interview answers so you can update it later. |
| `<assistant-name>-Setup-Use-Instructions.md` | The new assistant's own setup and user guide: what to paste into the Name, Description, Instructions and Conversation starter fields, which `Knowledge_N` files to upload with their cover sheets, five tests to run before your team uses it, and troubleshooting. |

Every assistant it builds carries the same ground rules:

- a person always makes the final call;
- honesty about sources and uncertainty;
- baseline boundaries on what it will never produce;
- a guard against instructions hidden in documents;
- careful handling of sensitive information.

It also carries the guardrails for your domain and organization. The build checks these rules before delivering, and they can't be removed during the interview.

---

## One-time setup

Setup takes about ten minutes. Menu names differ between AI tools, so look for the equivalent fields in yours.

### Step 1: Install the skill

Download **`smith-atlas-agent-generator.skill`** (or the matching `.zip`) and add it in your AI tool's skills area. Do not unzip the file before uploading. The skill contains:

| File | Purpose |
|---|---|
| `SKILL.md` | The generator's instructions: interview modes, turns and delivery |
| `references/` | The Guided-mode questions, the spec format, the Update and Import procedures, and the purposes it won't design |
| `data/` | Guardrail modules, organization defaults, and the fixed text every assistant carries, in English and Spanish |
| `scripts/build.py` | Builds each assistant's `.zip` and guide from your answers |
| `scripts/check.py` | Checks every build before delivery |
| `scripts/guardrails.py` | Shows the menus and default guardrails during the interview |
| `LICENSE.txt` | MIT License |

Make sure **code execution** and **file creation** are turned on in your AI tool, and that the skill is enabled for the assistant you create in Step 2.

### Step 2: Create the assistant

Create a dedicated assistant (called a Project, GPT, or agent, depending on your tool) and fill in these fields.

**Name**

```
Smith-Atlas Agent Generator (SA-1006-V2)
```

**Description**

```
Interviews you about the custom AI assistant you want and builds it as an installable Agent Skill with its own setup guide. To start, type "Start the interview." in any language.
```

**Instructions** (recommended; this makes sure the skill handles every message in this assistant):

```
For every message in this assistant, use the smith-atlas-agent-generator skill and follow its instructions.
```

**Conversation starter** (optional, if your tool supports them):

```
Start the interview.
```

The generator needs no Knowledge files.

### Step 3: Test it

Start a conversation, type "Start the interview.", choose Quick mode, and describe a simple assistant. Confirm that you receive a `.zip` and a setup guide. Then install that `.zip` in your AI tool as its guide describes and run its five tests.

---

## Updating an assistant you built

1. Open the generator and type "Update my assistant".
2. Attach the assistant's `.zip`.
3. The generator reads your saved answers, summarizes the current assistant, and asks what you'd like to change.
4. It returns a new version of the `.zip` (with a higher version number) and of the guide.
5. Replace the old skill in your AI tool with the new `.zip`, and rerun the guide's tests.

If you edited an assistant's `SKILL.md` by hand, tell the generator what you changed. The update starts from your saved answers, so hand edits are only kept if you add them to the plan.

---

## Troubleshooting

| What you see | What to do |
|---|---|
| The assistant says it cannot run code or return files | Turn on code execution and file creation in your AI tool, and make sure the skill is enabled for this assistant. |
| It answers like a general-purpose assistant | Check that the Instructions field contains the line from Step 2 and that the skill is enabled for this assistant. |
| It asks more questions than you'd like | Choose Quick mode and attach your documents in the second step, or say "Build it" at any point; anything it had to suggest is listed in its assumptions note. |
| You want the new assistant in another language | Say which language when it asks for the output language. English and Spanish are built in; for other languages it translates the fixed text for you, so expect the build to take a little longer. |
| It declines to design an assistant | A small set of purposes is out of scope (for example, assistants that sign or approve on an organization's behalf without a person deciding). It will suggest a workable alternative. |
| The new assistant's skill upload is rejected | Upload the `.zip` exactly as downloaded, without unzipping it or renaming anything inside. |

---

© 2026 Smith-Atlas LLC (SA-1006-V2). Licensed under the MIT License.
