---
name: strategy-check
description: Check a product strategy, product bet, or roadmap against ten strategy-level rules before any feature gets scoped. Use when the user says "strategy check", "is this a strategy", "check my product strategy", "pressure-test this bet", drafts or reviews a product strategy, roadmap, or annual plan, or starts product-thinking / a PRD for a new product line (not a feature inside an existing one). Not for feature scope, specs, or UX; those go to product-thinking or your spec process.
---

# strategy-check

Feature-level planning (the product-thinking skill in this repo, your spec process, buyer research) already enforces exclusions, the buyer, a metric and kill condition per bet, assumptions, current state, one page, plain language, and phases worth having on their own. This skill covers what they skip: whether the bet is a strategy at all.

Sources: a comparison of 15 published product strategies (TikTok, Stripe, Tesla, GitLab, Intercom, Netflix, FT, NHS; Ravi Mehta, Gibson Biddle, Melissa Perri, Lenny Rachitsky, Des Traynor, Ed Biden) plus five gaps the comparison missed (rules 6-10).

## Rules that do not bend

- **A rule with no answer gets `MISSING`, not a guess.** Write what you searched. Do not fill a rule from model knowledge about the market.
- **An answer must be specific enough to be wrong.** "Better data" fails. "Unit-level lease outcomes on 80k units that no listing site has" passes.
- **Evidence beats assertion.** Rule 6 and rule 1 need a source (a doc, a quote, a number). Model output is not a source.
- **The verdict is binary per rule:** `PASS`, `WEAK` (answered, not specific or not sourced), or `MISSING`.

## The ten rules

### From the strategy comparison

1. **Company goal.** Which company strategy line does this hang off? Quote it and link the source. If the company has no strategy, stop and say so: product strategy comes second. A revenue target alone is a goal, not a strategy.
2. **Only us, hard to copy.** What can we do that a competitor cannot buy or build in a year? Name the asset (data, distribution, relationships, cost). If a named competitor already does it, label the bet "keeping up" and say so in the verdict.
3. **Competitors and the change-course trigger.** Name 2-3 competitors or alternatives (including "do nothing" and spreadsheets). Write the event, decided in advance, that would make us change course: "If <competitor> ships <X>, we stop <Y>."
4. **Who it upsets.** Name the stakeholder, team, or customer segment that loses something. If nobody loses anything, it is a wish list.
5. **End state first, then work back.** Describe the destination in 2-3 sentences. Then list the steps backwards from it to today. Each step must be worth having if the next one never ships.

### Gaps the comparison missed

6. **Evidence behind the insight.** Rule 2's "only us" claim needs proof: a customer quote, a usage number, or a commitment signal. Rate it on this evidence ladder (levels after Matt Lerner's "Reverse Engineering Demand"): 0 = internal opinion or a recollection with no recording; 3 = search trends, review mining, partner interviews; 4 = past-behavior buyer interviews, a signed pilot, a false-door or email test sale; 5 = paid-intent landing test, concierge delivery to a paying customer, a closed deal with a recorded reason. Level 0 = `WEAK`.
7. **Distribution.** How does the product reach the buyer? Name the channel and the owner (sales motion, partner, self-serve, existing customer base). "We'll market it" = `MISSING`.
8. **Payer vs user.** Name who pays and who uses it. If they differ, say what each one gets and what the payer measures at renewal.
9. **What we stop doing.** Name the work, product, or team time this bet takes away from. A strategy that only adds work is not funded.
10. **Review date.** Give the date the bets get checked and the number each one is judged on. No date = `MISSING`.

## Steps

1. Read the strategy, bet, or roadmap the user gave. If none exists yet, ask for the one-paragraph version first.
2. Search the project's docs (strategy pages, buyer research, past plans) for answers to each rule before asking the user.
3. Score each rule `PASS` / `WEAK` / `MISSING` with a one-line reason and the source.
4. Output one table: rule, verdict, the answer as written, what would make it pass.
5. Lead the reply with the count: "N of 10 pass." Then name the single weakest rule to fix first.
6. Ask the user only for answers that are not in any doc (rules 3, 4, 9 usually).

## Hand-offs

- Rule 1 or 2 fails: stop. Do not hand to product-thinking or a spec until they pass.
- All pass: hand the bet to `product-thinking` (scope) or your spec process (engineering handoff), and carry the rule 5 end state and rule 10 review date into it.
- A comparison claim between groups in rule 6 ("customers who use X renew more"): check it for selection bias before it counts as evidence.

