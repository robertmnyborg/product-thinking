---
name: job-card
description: Build and use a quote-backed Jobs-to-be-Done card per product, so PRDs, specs, positioning, and outreach point at a real buyer and a real job. Use when the user says "job card", "jobs to be done", "who is this for", "what job does this serve", "extract the job from this call", "translate this into messaging", "headline test", or starts a PRD, spec, or outreach sequence for a product that has no card under its project `jobs/` folder.
---

# job-card

A job card is one file per job: `jobs/<job-name>.md` inside the project folder. Every entry on the card is a customer's words with a source and an evidence level. Product work cites the card. Marketing work is generated from the card.

Method sources: Matt Lerner / SYSTM JTBD canvas and B2B interview questions, "Finding Language/Market Fit" (First Round Review), "Reverse Engineering Demand" (SYSTM, evidence strengths). The forces vocabulary (push, pull, anxiety, inertia) follows Bob Moesta's switch interview.

## Rules that do not bend

- **A card entry is a quote, never a summary.** Paraphrase destroys the verbs that `translate` needs.
- **Every entry carries `[source, level]`.** Levels are defined in `references/evidence-ladder.md`. An entry without a source is level 0.
- **Model output is level 0.** A simulated interview, a guess, and an internal opinion about customers are all level 0, including opinions from sales and executives.
- **The card records absence.** If no quote exists for a field, write `NONE FOUND` and the sources searched. Do not fill the field.
- **A job exists at 3+ quotes of level 3+ from 2+ sources. Demand exists at 1+ commitment signal of level 4+.** A commitment signal is money or time already spent on the problem, a paid pilot, a beta commitment, or an introduction to the decision-maker.

## Mode: extract

Input is a transcript, a review set, a forum thread, or a CRM note export.

1. Run the trustworthy-insights skill in this repo. Follow all five steps of that skill.
2. Copy `references/card-template.md` to `jobs/<job-name>.md` in the project folder if the card does not exist.
3. Read the source for each card field in this order: struggle, alternative solutions, trigger, where the buyer looked, desired outcomes, anxieties, inertia, other stakeholders, commitment signals.
4. Add each quote to the card with the source ID, the timestamp, and the evidence level.
5. If the speaker works for your own company, do not add the quote. Your colleagues are not buyers.
6. If a buyer uses a vague word ("better", "easier", "visibility"), add the word to the `Probe next call` list on the card.
7. For each friction in `references/frictions.md` that no quote covers, add the probe question for that friction to the `Probe next call` list.
8. Run the quote verification pass from trustworthy-insights step 5a against the card. Remove each quote that is not found verbatim.
9. Write the job statement (`When I / I want to / So that I can`) only from verbs that appear in the quotes.
10. Update the `Gate status` block on the card. Expected result: the block states the counts and says PASS or FAIL for the job line and the demand line.

## Mode: translate

Input is a card. Output goes to `jobs/<job-name>.messaging.md`.

1. If the card fails the job line of the gate, stop. Report the missing evidence.
2. List the verbs and nouns that buyers used for the struggle and the outcome. Record the count of sources for each word.
3. Write headlines in three groups: struggle, outcome, and social or emotional. Write 2 or 3 headlines in each group. Use only the words from step 2.
4. Start each outcome headline with an action verb, so that the headline completes "Now you can ___" without those three words.
5. Write each struggle headline in the first person, in the buyer's voice ("We're not ready for an audit."). Do not write a rhetorical question.
6. Remove every headline that contains "all in one", "faster", "better", "easy", "smart", "revolutionary", "seamless", "platform", or "AI-powered". If the card gives a number for the vague word ("in 3 clicks", "an afternoon every week"), use the number.
7. Write the positioning line against the most-cited alternative solution on the card.
8. Write the accusation audit. State each anxiety from the card as the buyer's suspicious inner voice ("I've been burned by this promise before"). Write one counterargument that cites a fact for each anxiety. For each inertia quote on the card, use the fix pattern for that friction from `references/frictions.md`.
9. Write the channel list from the `Where the buyer looked` field.
10. Write a five-second test script for the headlines. Testers do not need to be perfect customer matches: the test checks comprehension, not purchase intent. Run it with 3 to 5 people.
11. Include both exposures in the script. The first exposure lasts 5 seconds, then asks "What did that say?", "What do you think that means?", and "What additional questions do you have?". Ignore design feedback and copy advice; record only what the person understood.
12. The second exposure has no time limit. The tester asks the person to say every thought aloud.
13. State the pass bar in the file: 4 of 5 people explain the headline in their own words. A person who repeats the headline did not understand the headline.
14. Do not run an ad test before a headline passes the five-second test.
15. Do not copy a rewritten or approved testimonial onto a card. A testimonial that the seller reworded is marketing copy, and the card holds only the words the buyer said first.

## Mode: model

Input is a product with a card. Output is `growth-model.md` in the project folder, next to the `jobs/` folder. Source: SYSTM "Map Your Growth Model" worksheet.

1. Copy `references/growth-model-template.md` to `growth-model.md` in the project folder.
2. Write the North Star as the count of times a customer gets the job on the card done.
3. Run the five North Star tests in the template. If the North Star is a ratio, a percentage, or revenue, replace the North Star.
4. List the drivers that move the North Star. Start with the first-order drivers and work backward.
5. Record a baseline and the query path for each driver. If no query exists, write `Unverified`.
6. Run the four key-driver tests on each driver. Keep 1 to 3 key drivers.
7. Run the three rate-limiting-step tests on each key driver. Name one rate-limiting step.
8. List up to 6 nuance metrics, each with the failure the metric catches.
9. If the product depends on repeat use, write the habituation threshold or the query that will find it.
10. Record an owner and a target for each key driver. If the user has not named an owner, write `OPEN`.

## Mode: simulate

Simulation is practice and question planning. Simulation never produces card evidence.

1. If the user has not run this mode before, run it first on an unrelated considered purchase (a robot vacuum, dental aligners, dance lessons).
2. Run the question chain in `references/simulate-prompts.md` in order. Choose one outcome and one trigger before you continue.
3. Write the output to `jobs/<job-name>.simulated.md`. Put `LEVEL 0: SIMULATED, NOT EVIDENCE` on the first line.
4. Do not copy any simulated line onto a card.
5. Convert each simulated anxiety, alternative, and trigger into an interview question. Add the questions to the `Probe next call` list on the card.

## Gate

Run the gate before you write or review a PRD, spec, brief, one-pager, or pitch for a product.

1. Read two header lines from the document: `Job card: <path>` and `Driver: <name>`.
2. If the document carries `Job card waiver: <reason, who, date>` in place of the two lines, report `WAIVED` and stop. A waiver is a human decision for work with no buyer evidence yet (a spike, an internal tool). Do not write a waiver without the user's instruction.
3. If either line is missing, report FAIL.
4. Count the evidence rows on the card. An evidence row is a table row that ends with a source cell and then an integer level cell. Skip the `Gate status`, `Sources searched`, `Probe next call`, and `Job statement` sections.
5. The job line passes at 3+ rows of level 3+ from 2+ distinct sources. The demand line passes at 1+ row of level 4+ in section H.
6. Look for the driver name in `growth-model.md` beside the `jobs/` folder. A missing driver fails. A driver of revenue fails, because revenue is the output, not a driver.
7. Report PASS only when both card lines pass and the driver is found. Anything you cannot parse counts as missing.

Worked examples live in `fixtures/demo/`: `prd-pass.md` passes, `prd-nocard.md` fails on the missing card line, `prd-baddriver.md` fails on the driver, and `prd-waiver.md` is waived.
