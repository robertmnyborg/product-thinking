---
name: procedure-writing-rules
description: "Write procedural text so a reader who was not there can execute it cold. Applies ASD-STE-100 (Simplified Technical English) to any numbered steps, runbook, how-to guide, onboarding checklist, access checklist, or the step-by-step sections of a skill or playbook. Use when authoring or editing instructions someone else will follow. Do NOT use for chat replies, analysis, outreach, marketing copy, or strategy memos."
---

# Procedure writing rules

Procedural text has one job: a reader who was not in the room executes it correctly on the first try. That reader is tired, is skimming, and does not share your context.

These rules come from **ASD-STE-100** (Simplified Technical English), maintained by the ASD Simplified Technical English Maintenance Group. It was built in 1986 for aircraft maintenance manuals, so that a mechanic could not misread a step. It is the right standard for a runbook and the wrong standard for anything you argue rather than execute.

## Scope

**Applies to:** numbered steps, runbooks, how-to guides, onboarding and access checklists, migration or setup instructions, incident procedures, templates someone fills in, acceptance criteria phrased as actions, and the step-by-step sections of a skill or sales or support playbook.

**Does not apply to:** chat replies, analysis, strategy memos, customer-facing copy, outreach, or the reasoning sections of a planning doc. Those stay in your normal writing style.

**Precedence.** Inside procedural text these rules **override** any terse, note-taking style the rest of the document uses. Articles are required and fragments are not permitted here. A dropped article is a saved keystroke and a lost reader. Plain-writing basics still apply: no filler adverbs, no passive voice, no vague declaratives.

## The rules

1. **One instruction per sentence.** One step does one thing. If a step contains "and then," it is two steps.
2. **Start with the verb, in the imperative.** "Export the report." Not "The report should be exported." Not "You will want to export the report."
3. **20 words maximum per step.** 25 for a descriptive sentence. A longer sentence is a step you have not finished splitting.
4. **Use articles. Write complete sentences.** "Set the filter" beats "set filter."
5. **One word, one meaning. Never vary the term.** If the thing is `the account`, it is `the account` in every step. Elegant variation ("the customer," "the client," "the record") makes the reader wonder whether you mean a fourth thing.
6. **No `-ing` forms** except inside a proper name. "Before you send the invoice," not "before sending the invoice."
7. **No metaphor, no idiom, no analogy.** "Spin up," "kick off," "loop in," "under the hood" all fail. Say what happens.
8. **Put the condition before the action.** "If the total is wrong, cancel the order." Not "Cancel the order if the total is wrong." The reader must know whether the step applies before they read the step.
9. **Put the warning before the step it guards**, never after. A caution below the step arrives too late to be a caution.
10. **Name the object every time. No pronouns across step boundaries.** "It" in step 4 refers to something the reader chose in step 2, and they no longer remember which.
11. **State the expected result.** Every step a reader can get wrong silently ends with what they should see. Without it there is no way to verify a step short of running the next one.
12. **Never leave a prohibition as a trailing fragment.** "Not on a schedule" reads as an aside. "Do not put the report on a schedule" reads as a rule.

**We take the rules, not the dictionary.** Full STE also constrains vocabulary to about 900 approved words, enforced by a checker (HyperSTE, Congree, the TechScribe checker). Without a checker, a vocabulary rule nothing verifies is just decoration. Domain terms stay as they are: product names, field names, and file names are technical names, which full STE permits anyway.

## Before and after

**A build instruction:**

> Give the assistant the workflow notes and ask for a script that runs the report once, for today's data — not on a schedule, not as a dashboard.

becomes:

> Give the workflow notes to the assistant. Ask the assistant for a script that runs the report one time, on the data of today. Do not put the script on a schedule. Do not build the report as a dashboard.

The two prohibitions were trailing fragments after a dash. A reader skims past those. As sentences they are rules.

**A publish step:**

> Share the deck (on sign-off): shared drive, view-only link. Folder: Client Reviews for customer decks, Internal for team drafts.

becomes:

> After the deck gets sign-off, share the deck from the shared drive. Set the link to view-only. For a customer deck, put the deck in the `Client Reviews` folder. For a team draft, put the deck in the `Internal` folder.

The original compresses two independent choices into one comma. The reader must work out that the folder depends on the deck type. The rewrite makes it a branch they cannot miss.

**A checklist step:**

> From the steps, enumerate every system the workflow touches and build the access checklist — one row per system: what login it needs · who grants it · verified yes/no.

becomes:

> List every system that the workflow touches. Write one row for each system. In each row, record the login, the person who grants the login, and whether you verified the login.

The middle-dot list was formatting standing in for a sentence. It survives fine as a table. It does not survive as prose.

## What this costs

STE trades memorability for precision. A figurative line is usually the one a reader repeats back to you, and rule 7 deletes it. Accept that inside a procedure and refuse it everywhere else. A runbook nobody quotes is working correctly. A strategy memo nobody quotes is not.

Expect procedural text to get roughly 30 to 50 percent longer in word count and faster to execute. Length is not the metric. First-try success is.

## How to tell it works

Give a rewritten procedure to someone who has not done the task. Count their clarifying questions and failed first runs, and compare with the original version. If the count does not drop, the rewrite did not help.
