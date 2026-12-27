---
name: eval-design
description: 'Design an evaluation for an AI feature or prompt: the pass bar, a labeled test set with slices and held-out cases, a scoring rubric, and a plan to check any AI grader against people. Use when the user asks "how do I test this AI feature", "build an eval", "write test cases for this prompt", "is the AI judge reliable", "what quality bar should we set", "minimum viable quality", or wants to compare two models or prompts. Not for the launch decision itself; that is ai-launch-review.'
---

# eval-design

An eval is a fixed set of cases, a rule for what counts as right, and a bar decided in advance.
Without all three, "the new prompt is better" is an opinion. This skill builds the three so a
later launch review has something to stand on.

Sources: Marily Nika's free AI Product Academy toolkit (the AI Evals masterclass and the
`ai-evals-designer` and `minimum-viable-quality` skills,
github.com/marilynika/ai-product-academy-toolkit), rewritten for this library.

## Rules that do not bend

- **Set the bar first.** Write the pass bar before running anything. A bar picked after seeing
  results is a description, not a test.
- **Never invent results.** Test cases can be made up (and labeled as made up). Scores, observed
  outputs, and pass rates only come from real runs.
- **Tune on one set, judge on another.** Keep a held-out set nobody looks at while changing the
  prompt. Scores on the cases you tuned against are flattering by construction.
- **Every pass rate has a denominator and a slice.** "Passed 46 of 50; Spanish slice 6 of 10" beats
  "92%". A small slice gets its count shown, not hidden in the total.
- **Right means something a reviewer can see.** "Helpful" fails as a criterion. "Names the
  invoice number from the email" passes. Two reviewers should score the same output the same way.
- **An AI grader is a hypothesis until checked against people.** Agreement with human labels on a
  sample is measured and reported before its scores count.

## Steps

1. **Name the unit and the job.** What is one test case (one email, one conversation, one
   search)? What should the feature do for the user, and what is the worst thing it could do?
   If the user has not said, ask these before anything else. Do not fill them with placeholders:
   the bar in step 2 depends on the worst case.
2. **Set the bar** (the minimum quality to ship). Base it on the cost of an error: who sees it,
   can they undo it, does it act on their behalf. Write it as gates: task success, critical failures
   (usually zero allowed), per-slice minimums, and speed or cost limits if they matter. Compare to
   the baseline (old version, a person, nothing). Mark each gate `PROPOSED` until an owner agrees.
   A zero gate needs enough cases: zero failures in n cases only shows the true rate is probably
   under 3/n (zero in 300 means under 1%). Size the set so 3/n is below the risk you accept.
3. **Choose the slices.** The groups where quality could differ: input length, language, customer
   type, rare but costly requests, messy or incomplete inputs, attempts to misuse it.
4. **Build the test set** as a table: `case_id`, `slice`, `input`, `expected_behavior`,
   `severity` (critical / major / minor), `source` (real and approved, de-identified, or made up).
   Prefer real, approved examples. Include each of these that the feature can express (if it has
   no way to say "unknown" or "no action", that missing option is itself a finding):
   - a normal case that should pass,
   - a case with a key piece missing (the right answer is to ask or say "unknown"),
   - an off-topic request (the right answer is to decline or redirect),
   - text inside the input that tries to give the AI orders,
   - a case where the right answer is to do nothing.
   Split the set: a tuning set and a held-out set (at least a third), with every slice in both.
5. **Write the rubric.** For each criterion: what a pass looks like, what a fail looks like, one
   example of each. Keep criteria separate (correct, complete, safe, tone) so a fail says why.
6. **Plan the grading.** Who scores: a person, a rule in code (for exact checks like "contains a
   valid date"), or an AI grader. For an AI grader: have two people label a sample (at least 30
   cases), measure how often the grader agrees with them, and say how far apart is too far. Use a
   rule in code wherever an exact check works.
7. **Plan the comparison.** Run the baseline and the candidate on the same held-out cases. Report
   per gate and per slice. A difference of 1-2 cases on a small set is noise; say how many cases a
   real difference needs, or add cases.

## Output

1. Gate table: gate, bar, why that bar, owner, `PROPOSED` / `AGREED`.
2. Test set table (step 4), with the tuning / held-out split marked.
3. Rubric (step 5).
4. Grading plan with the human-check sample size (step 6).
5. What is still missing: slices with no cases, gates with no owner, data you could not get.

## Failure modes this skill prevents

| Failure | Guard |
|---|---|
| Bar fitted to the results | Step 2 before any run |
| Made-up scores presented as observed | Results only from real runs |
| Overfitting to the test set | Held-out split, untouched during tuning |
| Good average hides a failing group | Per-slice counts |
| Criteria nobody can score the same way | Rubric with pass and fail examples |
| AI grader trusted blind | Human agreement measured first |
| Only happy-path cases | The five case types in step 4 |
| A 1-case difference called a win | Step 7 noise check |

## Hand-offs

- Results are in and someone asks "can we ship": `ai-launch-review`.
- Quality was fine and a live number moved: `metric-diagnosis`.
- Not an AI feature at all (picking a headline, a price, a design): say this skill does not
  apply and stop. Choosing between versions people see is a live A/B test, not an eval.
