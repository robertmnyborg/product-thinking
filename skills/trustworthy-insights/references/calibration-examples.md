# Calibration Scale Examples

Worked examples of few-shot calibration scales for different customer analysis types. Use these as templates when building calibration for a specific analysis.

## Example 1: Churn Risk Analysis

**Context:** Analyzing churned customer interviews to determine if a new feature would win them back.

### 5-Level Scale

**Level 1: Strong Win-Back Signal**
Definition: Customer explicitly states the missing capability was *the* reason they left, and would return if it existed.
Example response: "We loved everything about the platform except we couldn't do X. We switched to Competitor specifically for X. If you added it, we'd switch back tomorrow."
Why this level: Unambiguous causal link between missing feature and churn. No hedging. Active desire to return.

**Level 2: Moderate Win-Back Signal**
Definition: Customer mentions the capability as a significant factor in their decision, among other reasons.
Example response: "X was definitely part of why we left. We also had some issues with onboarding, but if you'd had X and fixed the onboarding, we probably would have stayed."
Why this level: Feature is a necessary but not sufficient condition. Multiple factors at play, but feature is prominently mentioned.

**Level 3: Neutral / Unclear**
Definition: Customer mentions the capability but it's unclear whether it would change their decision.
Example response: "Yeah, X would have been nice to have. I mean, we left mostly because of pricing, but X would have been a plus."
Why this level: Feature is acknowledged but positioned as a "nice to have" rather than a decision driver. Primary churn reason is different.

**Level 4: Weak Signal**
Definition: Customer doesn't spontaneously mention the capability; only acknowledges it when prompted.
Example response: (When asked about X) "Oh, I guess that could be useful. We never really thought about it when we were evaluating though."
Why this level: No organic mention. When prompted, response is lukewarm. Feature wasn't part of their mental model.

**Level 5: Anti-Signal**
Definition: Customer indicates the capability wouldn't matter or might even be negative.
Example response: "Honestly, adding more features isn't what we need. The product was already too complex. We wanted something simpler."
Why this level: Actively contrary to the hypothesis. Adding this feature might worsen the problem they experienced.

---

## Example 2: Feature Prioritization (Satisfaction Impact)

**Context:** Scoring how much a proposed feature would improve satisfaction for current users.

### 4-Level Scale

**Level 1: High Impact — Removes Active Pain**
Definition: Feature solves a problem the user currently works around with significant effort.
Example response: "I spend 2 hours every week manually exporting data and reformatting it in Excel. If this was automated, it would save my team 8+ hours a month."
Why this level: Quantifiable current pain. Active workaround exists. Time savings are concrete and significant.

**Level 2: Medium Impact — Improves Existing Workflow**
Definition: Feature makes something easier that users can already do, but with friction.
Example response: "We can do reporting now, but it takes a few extra clicks and the filters aren't quite right. Having better filters would make the reports more useful."
Why this level: Acknowledges current capability exists but is suboptimal. Improvement is incremental, not transformational.

**Level 3: Low Impact — Nice to Have**
Definition: Feature would be appreciated but doesn't address an active need.
Example response: "That sounds cool. I don't think we'd use it a ton, but it's the kind of thing that makes a product feel polished."
Why this level: Positive sentiment but no connection to current workflow pain. "Sounds cool" without usage conviction.

**Level 4: No Impact — Irrelevant**
Definition: Feature doesn't connect to the user's use case or needs.
Example response: "We're a small team, so enterprise SSO isn't really on our radar. Maybe if we grow, but it's not something we think about."
Why this level: Explicitly outside their context. No current or near-term relevance.

---

## Example 3: Product-Market Fit Signal (Survey)

**Context:** Analyzing "How would you feel if you could no longer use [product]?" responses.

### 3-Level Scale (Sean Ellis Test)

**Level 1: Very Disappointed**
Definition: Response indicates deep dependency or emotional attachment to the product.
Example response: "I'd be devastated. We've built our entire workflow around it. Finding a replacement would take months and nothing else does X as well."
Why this level: Emotional language ("devastated"), structural dependency ("entire workflow"), and competitive moat ("nothing else does X").

**Level 2: Somewhat Disappointed**
Definition: Response acknowledges value but suggests alternatives exist.
Example response: "I'd be annoyed. It's really convenient, but I could probably find something else that does most of what I need."
Why this level: Positive but not dependent. "Convenient" not "essential." Actively considers alternatives without distress.

**Level 3: Not Disappointed**
Definition: Response indicates low attachment or active dissatisfaction.
Example response: "Honestly? I'd probably just go back to spreadsheets. I only use it because my manager set it up."
Why this level: No personal investment. Usage is externally driven, not by personal choice or value recognition.

---

## Building Your Own Scale

When creating a calibration scale for a new analysis:

1. **Start from the decision** — What levels correspond to actionable decisions? (e.g., "build it" vs. "don't build it" vs. "need more data")
2. **Use real responses as anchors** — Skim 5-10 responses first to understand the range
3. **Define boundaries explicitly** — What distinguishes Level 2 from Level 3? Write it out.
4. **Include the reasoning** — "Why this level" forces precise thinking about classification
5. **Test with edge cases** — Find a response that's hard to classify and refine the scale
6. **Validate with the user** — Before running the full analysis, share 2-3 calibration examples and confirm alignment
