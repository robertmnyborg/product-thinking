# Reply triage: stop the sequence, surface the reply

When you contact dozens of people, replies get lost. This flow finds every reply, stops that contact's sequence, and shows the user the reply with enough history to answer well.

## Step 1: List active contacts

Read the tracking fields (`sequences.md`) from the CRM or the tracking sheet. Keep contacts with `status = active`. For each, collect email, sequence, current step, last touch date, thread ids, and the research used.

## Step 2: Search the inbox

If you have an email connector, search for inbound mail from those addresses in the last 14 days, for example:

```
from:(a@example.com OR b@example.com OR ...) newer_than:14d
```

Split long address lists into batches of about 30; search engines cap query length. Without an email connector, ask the user to paste the replies or export the threads.

For each thread, read the latest message. If the sender is the contact (not the user), it is a reply.

## Step 3: Sort each reply

| Reply type | How to spot it | Action |
|---|---|---|
| Real reply | From the contact, written by a person | Stop the sequence: `status = replied`. Do not advance the step. |
| Out of office | Auto-reply headers, "Out of office" or "Automatic reply" subjects | Do not stop the sequence. Note the return date. The next touch goes out on schedule, or after their return date if it is later. |
| Bounce | Mailer-daemon sender, delivery failure notice | `status = bounced`, stop the sequence, flag it. The address is probably wrong; the user decides whether to fix it and restart. |
| Colleague reply | Different sender, same company domain | Stop the sequence. Flag: "Reply from [sender], not the original contact [name]." |
| Already triaged | `status` is no longer `active` | Skip. Never show a reply twice. |

## Step 4: Show the queue

Put every reply in one message, newest first (invented example):

```
## Outreach replies: 2 new since last triage

### 1. Marcus Bell, Thornbury Digital
Replied: Tue 09:14, 2 days after the Day 0 email
Sequence: advisor-peer-3touch, step 0 sent, Day 3 LinkedIn STOPPED
Research used: agency's published accessibility guide (MEDIUM)

Their reply:
> Interesting. Clients keep asking us what fixes are worth first.
> Do you have numbers for B2B sites? Wed or Thu next week works.

Our messages in this thread:
1. Day 0 email, subject "Audits": [full body]

CRM record: [link]

### 2. [next reply, same format]

Next:
- "draft reply to 1"
- "mark 2 as meeting booked"
- "mark 2 as not interested" (status done, 90-day re-engagement)
- "mark all reviewed" (you handled them elsewhere)
```

End with a count: "2 replies triaged. 1 waiting on your answer. 1 marked meeting booked."

## Drafting a reply

When the user says "draft reply to N":

1. Re-read the whole thread and the research note.
2. Answer their question first. Do not restart the pitch.
3. Keep it under 100 words with a two-option ask (`channels.md`).
4. Keep the thread's subject. Do not write a new one-word subject.
5. Save it as a draft in the thread for the user to send.

## Running on a schedule

If the user runs triage on a schedule (a daily job, a reminder), send one notification per reply, not a daily digest. Each notification holds the contact, the reply text, the step that got stopped, the research used, and links to the thread and CRM record. One notification means one decision.

## Hard rules

- Stop the sequence on a real reply, at once. Nothing automated goes to someone who engaged.
- Never auto-respond, not even to an out-of-office. The user decides.
- Always show the research used in the original outreach, so the user answers with continuity.
- If replies older than 14 days may have slipped, widen the window when the user asks ("check replies, last 30 days").
