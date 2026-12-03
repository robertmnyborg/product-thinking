# Lead-gen batch: find, qualify, segment, draft in waves

Use this when the user wants new leads, not a draft for one named contact.

## Step 1: Get the criteria (ask once, all together)

Ask every question in one message:

1. **Persona(s):** buyer, advisor, pre-decision, LinkedIn-primary, or mixed (see `sequences.md`).
2. **Geography:** none, a region, a country, a city.
3. **Company fit:** size (employees, revenue, customers), industry, the tools they run, a trigger event (recent launch, funding, hiring for a role).
4. **Titles to target**, if known. Examples for the invented Fernhill: Director of Ecommerce, Head of Digital, Accessibility Lead (buyer); Agency Founder, Head of Client Services (advisor); Redesign Lead, Product Owner (pre-decision).
5. **Exclusions:** current customers, open deals, accounts another rep owns, anyone contacted in the last 90 days.

## Step 2: Find and qualify

Use the sources the user has:

- **A prospecting or enrichment tool** (if you have a connector): search contacts by company and title, or search companies first and then their people.
- **Your CRM:** old leads that went quiet more than 90 days ago, closed-lost deals with a new trigger event.
- **Public sources:** company sites, job posts, press releases, conference speaker lists.

**Confirm before you spend or write.** Enrichment tools often charge per contact, and many sync new records into the CRM. Tell the user how many lookups you plan, the cost if the tool shows one, and whether records will land in the CRM. Run only after they say yes.

Qualify each lead before it reaches a draft:

- Matches the persona and the company-fit criteria.
- Not on the exclusion list. Check the CRM for an existing owner or open deal.
- Has at least one channel you can reach (verified email, LinkedIn profile, or phone).
- Has, or can get, a named situation (`research.md`). A lead with no situation gets a LOW-confidence draft at best; flag it.

## Step 3: Segment by persona

Assign each lead a sequence with the decision tree in `sequences.md`. Do not auto-assign a lead whose persona is unclear; flag it.

Show a summary:

```
Found 23 contacts.
- buyer-3touch: 14
- advisor-peer-3touch: 6
- pre-decision-3touch: 2
- Unclear, need your call: 1

Draft the first wave of 10, or show the full list first so you can cut?
```

Default to drafting the first wave when the list has 50 or fewer leads. For longer lists, default to showing the list first.

## Step 4: Draft in waves of 10

Ten is the most a person can review well in one sitting. For each lead in the wave, run the research (`research.md`) and draft step 0 of their sequence (`channels.md`).

Present the wave as a numbered list (invented example):

```
## Wave 1 of 3 (10 of 23)

### 1. Dana Whitfield, Kestrel Outdoor (buyer)
To: dana@example.com
Subject: Checkout
Research: checkout relaunch + 4 unlabeled payment fields + ~2% of orders (HIGH)

[body]

### 2. Marcus Bell, Thornbury Digital (advisor)
To: marcus@example.org
Subject: Audits
Research: agency's published accessibility guide, no client-specific finding (MEDIUM)

[body]

[...]

Reply with:
- "approve all", or "approve 1, 3, 5-10"
- "edit 2"
- "skip 4" (removes them from outreach)
- "next wave" (hold this wave, draft the next)
```

## Step 5: Save approved drafts

For each approved lead:

1. Put the draft where the user sends from: an email draft (if you have an email connector), a task in the sequencing tool, or a list in chat. Label it with the sequence id so reply triage can find the thread.
2. Record the tracking fields from `sequences.md` in the CRM or the tracking sheet, with `status = active` and `sequence_step = 0` once the user confirms the send.
3. Report: "Wave 1: 9 drafts ready, 1 skipped. Draft the next wave now?"

Never create a draft for a lead the user did not approve.

## Step 6: Finish

Repeat steps 4-5 until every lead is drafted or skipped. Then summarize:

```
Lead-gen run complete.
- 23 found
- 19 drafts ready for you to send
- 3 skipped in review
- 1 needs a persona call from you

Next touches come due on Day 3 (LinkedIn) and Day 7 (call + voicemail).
Run "check outreach replies" to triage responses.
```

## Hard rules

- Never run a paid lookup or a CRM write without the user's yes.
- Never draft more than 10 in a wave.
- Never auto-assign an unclear persona.
- Keep the research note with every draft, so reply triage can show what you said.
