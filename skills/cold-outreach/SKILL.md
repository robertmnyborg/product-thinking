---
name: cold-outreach
description: Find and qualify leads, research them, draft persona-specific cold outreach across email, LinkedIn, cold call, and voicemail, run a multi-touch follow-up sequence, and triage replies. Use when the user says "draft a cold email to", "write a LinkedIn message for", "cold call script for", "voicemail for", "start this contact on a sequence", "what should I send next", "find me leads", "build a list of", "check outreach replies", or "did anyone respond".
---

# Cold Outreach

A cold message works when it names something true about the reader, says one specific thing you can do about it, and asks for one small, concrete next step. Templates without research go to the trash. This skill makes you do the research first, keeps every message short, and stops the sequence the moment someone replies.

**You draft. The human sends.** Never send an email, connection request, or message, and never place a call. Put drafts where the user can review them (chat, an email draft, a task in their CRM) and let the user press send.

All companies, people, and numbers in this skill's examples are invented. The running example is Fernhill, a made-up SaaS tool that audits websites for accessibility problems and estimates the revenue those problems cost.

## Modes

| Mode | Say this | Follow |
|---|---|---|
| **Single draft** | "draft a cold email to [contact]", "LinkedIn message for [contact]", "call script for [contact]", "voicemail for [contact]", "start [contact] on [sequence]", "draft the next touch for [contact]" | Steps 1-5 below |
| **Lead-gen batch** | "find leads for [criteria]", "build me a list of [persona]", "draft outreach for new leads" | `leadgen.md` |
| **Reply triage** | "check outreach replies", "any responses", "triage outreach" | `reply-triage.md` |

If you cannot tell which mode the user wants, ask. The modes write to different places.

## Before the first draft: know what you sell

Ask the user once, then reuse the answers for every draft in the conversation:

1. What the product does, in one sentence a buyer would say.
2. The proof you can cite: a number, a customer result, or a finding you can produce for this prospect.
3. The sender's name, title, company, email, and phone.
4. Which personas you sell to (see `sequences.md`).

If the user has a positioning doc or a past email that worked, read it instead of asking.

## Single draft

### Step 1: Resolve the contact

Find the contact in the user's CRM (if you have a CRM connector) or in the list the user gave. Pull first name, company, title, and any notes about their market, team, or recent events. If you cannot find the contact, stop and ask. Do not draft against a guessed person.

### Step 2: Research before writing

Follow `research.md`. You need three things:

1. **A named situation**: a specific thing true about them (a launch, a hire, a market, a page, a public statement).
2. **A specific finding**: one concrete problem or opportunity tied to that situation.
3. **A number**: what that finding is worth, from real data.

If one is missing, write `[PLACEHOLDER: needs data]` in the draft and flag it. Never invent a fact or a number.

### Step 3: Pick the persona and channel

Pick the persona with the decision tree in `sequences.md`. If the user did not name a channel, default to email and say so.

### Step 4: Draft and self-check

Use the channel rules in `channels.md`. Before you show the draft, check it against that channel's hard checks. If it fails, fix it.

If the user asks you to break a rule (for example, "make the subject 'quick question'"), name the rule and why it exists, and show the version that follows it. Write the rule-breaking version only if they still want it after hearing why.

### Step 5: Output

```
## Draft: [Channel] to [Name] at [Company]

[the draft, ready for the user to send]

---
Research used: [situation], [finding], [number] (source: [where])
Confidence: HIGH / MEDIUM / LOW, [why]
Missing data: [PLACEHOLDERs, or "none"]
Next touch: [channel] on [date] (Day [N]), if this is part of a sequence
```

## Sequences

A sequence is a planned series of touches across channels, spaced over days. `sequences.md` holds the persona sequences, the cadence rules, and the tracking fields.

- **Start a contact:** resolve them, pick the sequence, record the tracking fields (in the CRM or the user's tracking sheet), draft step 0.
- **Advance a contact:** read their current step, draft the next one. Move the step forward only after the user confirms they sent it.
- **Stop a contact:** on a reply, a booked meeting, or a bounce. See `reply-triage.md`.

## Hard rules

- Never send. Draft only.
- Never invent research, quotes, or numbers. A placeholder beats a fake fact.
- Never guess a persona. The wrong sequence sends the wrong pitch and burns the lead.
- Always stop the sequence on a real reply. No automated touch goes out after someone engages.
- Check what labels in your data mean before you quote them. A field called "premium plan" may hold trial users; a "page views" count may include bots.

## Files

- `channels.md`: rules, templates, and examples for email, LinkedIn, cold call, and voicemail
- `research.md`: how to find the situation, finding, and number, and how to grade confidence
- `sequences.md`: persona decision tree, four example sequences, cadence rules, tracking fields
- `leadgen.md`: find, qualify, segment, and batch-draft new leads in waves
- `reply-triage.md`: find replies, stop sequences, and present each reply with its history
