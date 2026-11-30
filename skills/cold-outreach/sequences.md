# Sequences

A sequence is a series of touches across channels, spaced over days, written for one persona. The skill drafts each touch. The user sends it.

The four sequences below are examples built for Fernhill, an invented accessibility-audit SaaS. Keep the shapes; rewrite the angles for your product.

## Pick the persona

Ask these in order. Use the first yes.

1. **Do they buy and own the outcome?** (budget holder, team lead for the affected system) → `buyer-3touch`
2. **Do they advise the people who buy?** (consultant, agency, analyst, researcher) → `advisor-peer-3touch`
3. **Are they choosing before a build or rollout?** (redesign lead, project owner picking vendors or specs) → `pre-decision-3touch`
4. **Are they an individual who recommends tools to their own clients and lives on LinkedIn?** (freelancer, independent consultant) → `linkedin-primary-4touch`

If none fits or two fit, ask the user. Never guess.

Edge cases:
- **One company, many roles.** Pick by the person's role, not the company. At an agency, the head of client services gets `advisor-peer-3touch`; the agency's own head of web gets `buyer-3touch`.
- **A researcher inside a buyer's company** gets `advisor-peer-3touch`. Their job is to inform decisions, not make purchases.
- **No sequence fits the role well.** Use the closest one, tell the user, and suggest writing a new sequence for that role.

## Cadence rules

- **At least 2 business days between touches.** A call and its voicemail on the same day count as one touch.
- **At most 5 touches.** After that you are spam. Move the contact to a re-engagement list.
- **No weekends.** Count business days.
- **Each touch uses a different angle.** Same situation, new finding or new framing. Never "just bumping this".
- **Stop on:** reply, booked meeting, bounce.
- **After the last touch with no reply:** status `done`. Wait 90 days before any new sequence. Re-enter early only on a fresh trigger event (a launch, a new role, a funding round).

## Tracking fields

Record these per contact, in your CRM (if you have a connector and a place for custom fields) or in a tracking sheet the user owns:

| Field | Value |
|---|---|
| `sequence_id` | e.g. `buyer-3touch` |
| `sequence_step` | 0-indexed step last sent |
| `last_touch_at` | date the user sent it |
| `status` | `active`, `replied`, `meeting_booked`, `bounced`, `done`, `not_interested` |
| `research_used` | situation, finding, number, confidence |
| `thread_ids` | email threads, so reply triage can find them |

Advance `sequence_step` only after the user confirms the send.

## Schema

Use this shape to write a new sequence:

```yaml
id: kebab-case-id
name: "Human-readable name"
persona: "Who it is for, by role"
email_subject_word: Checkout
primary_channel: email          # or linkedin
steps:
  - step: 0
    day: 0                      # business days from start
    channel: email              # email | linkedin | linkedin_connection | call | voicemail
    angle: >
      What this touch says and asks.
stop_on: [replied, meeting_booked, bounced]
on_completion:
  status: done
  followup: >
    What to do with the contact afterwards.
```

There is no auto-send field. Every touch goes to the user for review.

## buyer-3touch

For the person who owns the budget or the system the problem lives in. Subject word: `Checkout` (or the area you fix).

| Step | Day | Channel | Angle |
|---|---|---|---|
| 0 | 0 | Email | Named situation. One finding with its number. Two specific days. |
| 1 | 3 | LinkedIn | A different finding, same situation. "Worth a 15-minute walkthrough?" |
| 2 | 7 | Call | 37-second ask. Problem: they learn about the issue only after it costs them. Story: what you found on their site. Ask: 3 or 4 tomorrow. |
| 3 | 7 | Voicemail | Only if the call goes unanswered. Compressed problem and story. Send the follow-up email the same day. |

After: 90-day re-engagement list.

## advisor-peer-3touch

For consultants, agencies, analysts, and researchers who advise your buyers. They do not buy for themselves, so never pitch them as a buyer. Pitch peer to peer: your data sharpens the advice they give their clients. Subject word: `Audits`.

| Step | Day | Channel | Angle |
|---|---|---|---|
| 0 | 0 | Email | Open on your matching role ("I lead research at Fernhill"). Reference a specific piece of their published work if you can verify it, else "the work your team does for clients". Say what your data adds that public tools miss. Two specific days. |
| 1 | 3 | LinkedIn | Either a finding from their clients' industry that would surprise them, or a joint piece of research, only if you have a real idea. "Worth 15 minutes to compare notes?" |
| 2 | 7 | Call | 37-second ask. Problem: their clients make decisions on page-level checks, not on what it costs. Story: the layer you built. Ask: 3 or 4 tomorrow. |
| 3 | 7 | Voicemail | Only if unanswered. "I think what we built fits the work you do for clients." Same-day email. |

After: 90 days. Re-enter when they publish something new: "Saw your new report, wanted to revisit."

## pre-decision-3touch

For people choosing specs, vendors, or scope before a build or rollout. They are deciding what to build, not whether to buy something that exists. Tie every finding to a decision they still control. Subject word: `Redesign`.

| Step | Day | Channel | Angle |
|---|---|---|---|
| 0 | 0 | Email | Name the specific project ("saw the job post for a redesign lead"). Offer the findings from comparable sites before their spec locks. Two specific days, framed as "before [next milestone]". |
| 1 | 3 | LinkedIn | A different decision than the email (if email covered forms, LinkedIn covers navigation). Anchor to the named project. |
| 2 | 7 | Call | 37-second ask. Problem: teams pick patterns from what design likes or what competitors have, then retrofit fixes after launch. Story: findings from sites like theirs. Ask: 3 or 4 tomorrow, before the spec locks. |
| 3 | 7 | Voicemail | Only if unanswered. Same-day email. |

After: projects move slowly. Re-engage at the next public milestone (launch date, new hire, vendor announcement).

## linkedin-primary-4touch

For individuals who recommend tools to their own clients and answer LinkedIn faster than email. Pitch what helps them win and keep clients. Subject word for the optional email track: `Clients`.

| Step | Day | Channel | Angle |
|---|---|---|---|
| 0 | 0 | LinkedIn connection | Blank request. Blank requests often get accepted more than ones with a note. Test both on your audience. |
| 1 | 0 (a few hours after they accept) | LinkedIn | A question about their work: "When you pitch a site rebuild, how do you show the client what the old one costs them?" |
| 2 | 3 | LinkedIn | "Here's why I asked." Name the common problem (every freelancer sends the same free-scanner report). One surprising finding with a number. Offer to run one client site free. |
| 3 | 8 | LinkedIn | A short case: one real customer result you can cite. "Send me a site you're pitching, I'll run it, no charge." |
| 4 | 11 | InMail | Only if they never accepted. One line on what sets them apart from other freelancers, plus the free-run offer. |

Optional email track, only with a verified email: Day 0 email with the free-run offer; Day 4 email with the case result.

After: 90 days.
