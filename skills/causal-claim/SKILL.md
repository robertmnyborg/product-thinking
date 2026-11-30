---
name: causal-claim
description: Pre-register and red-team any comparison between groups before running it. Use when the work compares treatment vs control, users vs non-users of a feature, high vs low adoption, before vs after, or cohort vs cohort; when the question is "does X drive Y" or "do our products produce a measurable outcome difference"; when reporting a ratio, lift, gradient, or dose-response between segments; or when a number is headed for a slide, a customer, or an exec doc. Not for descriptive counts with no comparison.
---

# Causal Claim

A between-group number is a causal claim wearing a table. This skill forces the threats to
validity out **before** the first query, so the objection arrives from you and not from the
person who reads the finding.

Why it exists: in a typical outcome investigation, most of the course corrections are confounds
a pre-registration would have caught: new accounts ramping up inside the treated group, unequal
exposure windows, the wrong denominator, a mix difference that tracks treatment, and a skipped
step on the design ladder.

## When to use it

Invoke it before any query that groups by a cohort, tier, adoption band, or treatment flag,
and on any of the description triggers. Over-use is cheap: a needless pre-registration costs
a few minutes. A miss ships an uncontrolled number to an exec slide.

## Step 1: Print the pre-registration block first

Print this table before you run the first query. Fill every row. Write "unknown" where you
cannot answer, and treat each "unknown" as a caveat you owe the reader.

| Row | What to state |
|---|---|
| Mechanism | The physical story. How does treatment reach outcome, step by step? |
| Estimand | The one number that settles it. |
| Denominator | The unit the mechanism acts on. Derive it from the mechanism, not from convenience. |
| Treatment timing | When did treatment start, per entity? Compare it to the outcome window. |
| Outcome window | The date range. Confirm it is identical for both arms. |
| Exposure | Did both arms have the full window available? Tenure differences go here. |
| Selection | Who gets treated, and what else correlates with getting treated? |
| Instrumentation | Does the treated arm get measured more, or measured differently? |
| Composition | Which mix differences track treatment? Signup cohort, plan, platform, geography, account owner. |
| Instrument parity | Both arms must use one measurement source. Name it. |
| Slice count | How many cuts will you try? Declare the number now. |
| Falsifier | The result that kills the claim. Name it before you see the data. |

Three rows fail most often. **Denominator** must match the mechanism: if a feature acts on
each support ticket, a rate per *customer* is wrong and a rate per *ticket* is right.
**Treatment timing** must precede the outcome window: an adoption flag taken today, against
outcomes accumulated over the prior year, credits an account for months before it adopted.
**Exposure** must be equal: an arm that joined six months ago has half the window instrumented.

## Step 2: Climb the design ladder from the top

Start at rung 1. Drop a rung only when sample runs out. State the sample cost of each rung
before you pick one.

| Rung | Design | What it kills | What it costs |
|---|---|---|---|
| 1 | Within-entity, cycle by cycle (each purchase, renewal, or project) | Every fixed trait of the entity. Separates a real effect from mean reversion by shape | Severe sample loss. Needs repeat cycles on both sides |
| 2 | Within-entity, before vs after | Every fixed trait, but reversion still mimics it | Moderate loss. Watch for the pre-treatment dip: entities often adopt right after a bad stretch, so any rebound looks like an effect |
| 3 | Within-parent, sibling vs sibling (teams in one company, stores in one chain) | Parent policy, region, vintage, budget | Needs variation inside the parent |
| 4 | Matched pairs across a boundary | The matched dimensions only | Needs an external comparison source, and usually a second instrument |
| 5 | Cross-sectional, unmatched | Nothing | Free. Not evidence |

Rung 5 is the design an analyst dismisses on sight. Report it as a description, never as an
effect.

## Step 3: Report against the falsifier

State the falsifier result first, then the estimate. Report the sample that survived each
filter, as a table, so the reader sees selection happen. Say which rung you reached and why
you stopped there.

## Step 4: Red-team before you deliver

Write the three strongest objections a hostile analyst would raise. Answer or concede each
one inline. Run any objection that would flip the direction of the finding, before you
report the number.

Concede the design when the challenger is right. Hold the mechanism until you have checked
it. A fast full concession skips the check and gets half the concession wrong.

## Hard stops

Do not report a between-group ratio when the denominator is unstated.
Do not measure one arm with a truth source and the other with a proxy.
Do not report the favorable slice out of many without naming the slice count.
Do not call an effect an effect at rung 5.
Do not say data is missing until you have checked the source layer, not the summary layer.
Do not say a join is impossible until you have named the keys tried and the alternatives.
Do not name a same-day event as the cause of a before/after move until the entities it touched
carried at least half of the lost volume. A date match is a suspect, not an effect. Example:
thousands of pages removed on the day of a drop looked like the cause, but they had drawn 28
visits in two weeks against a drop of about 56 a day.
Do not use a series as an outcome until you have sampled its rows (top paths, event types, and
user agents). In one real case, a "clicks" series turned out to be mostly a background API
call, and the correction reversed the verdict.

## Common confounds, seeded

Check each against the analysis at hand. Add the confounds of your own domain as you find them.

| Confound | Why it bites |
|---|---|
| Capacity limits | When supply is fixed (seats, inventory, appointment slots), conversion falls as demand rises. Use a rate per available unit of supply, not per lead |
| New-account ramp | New accounts grow fast in their first year for reasons unrelated to treatment. They also tend to adopt new features first, so they land in the treated arm |
| Treatment timing tied to need | If treatment is applied when an entity hits a problem, treatment sits inside the problem period, and recovery looks like an effect |
| Addressable stage | A product usually touches one stage of a funnel. State which stages it can move and which it cannot, and measure only the band it can reach |
| Account management | Who manages the account (team, partner, owner) is often the dominant unmeasured confound. Hold it constant where the data allows |
| Influence ends early | If your product's influence ends at one step (sign-up, application, trial start), later steps depend on things you do not control. Do not credit them |
| Data presence | Whether a field is filled often tracks which upstream system the customer runs, not data quality or behavior |
| Bot traffic | Automated fetches measure crawl coverage, not demand. Count only the fetches that a real user's request set off |
| Seasonality | Most businesses have a peak and a trough season. Raw peak vs trough is a season effect. Use share of total, year over year, or a demand control |
| Provider mix | Referrals from outside platforms (search engines, AI assistants, marketplaces) come from several providers that change independently. Split every before/after by provider. Never let one vendor stand in for the whole channel |
| Outcome grain | Pick the outcome closest to value delivered (a task completed, a purchase made), not a convenient secondary signal |
| Capture vs generate | More leads through your product may be the customer's existing leads rerouted. The customer's own total, across all channels, settles it |
