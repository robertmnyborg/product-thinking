---
name: trustworthy-insights
description: This skill should be used when the user asks to "analyze customer data", "analyze interviews", "analyze survey responses", "review feedback", "analyze churn data", "code qualitative data", "find themes in responses", "summarize customer research", or when working with any qualitative or mixed-methods customer data. Prevents four common AI failure modes in customer analysis.
---

# Trustworthy Customer Insights Process

Structured safeguards against four AI failure modes when analyzing customer data (interviews, surveys, qualitative/mixed data). Apply this complete process every time — shortcuts produce unreliable findings.

## Mandatory Process (All 5 Steps)

### Step 1: Load Context

Before any analysis, establish four context components. Without these, outputs default to generic, non-actionable themes.

1. **Project context** — Specific scope and stakes (e.g., "Exploring whether to add feature X, major investment decision")
2. **Business goal** — What decision this informs, stated as specific outcomes (e.g., "Would this win back churned users or fail to solve core problems?")
3. **Product context** — Domain knowledge, current state, competitors, key tensions needed to interpret responses correctly
4. **Participant overview** — Who these people are (churned vs. active, tenure, segments) so evidence is weighted correctly

For survey data, also specify: column definitions, data format/coding, which columns are customer voice vs. metadata, and non-obvious scale interpretations.

**If any context component is missing, ask the user for it before proceeding.**

### Step 2: Set Quote Selection Rules

Apply these rules when extracting quotes from source material:

- Start where the thought begins, continue until fully expressed
- Include reasoning, not just conclusions
- Keep hedges and qualifiers — they signal uncertainty
- Include emotional language when present
- Cite with participant ID and approximate timestamp: `[P02 ~14:30]`
- Do NOT combine statements from different parts of the interview
- If a quote exceeds 3 sentences, break into separate quotes

### Step 3: Build Calibration Scale (If Categorizing/Scoring)

Skip only when doing pure thematic analysis with no scoring. For any analysis that rates, ranks, or categorizes responses:

Define 3-5 levels with concrete examples at each level:

```
Level: [Label]
Definition: [What this level means for the decision]
Example response: "[actual customer quote from this dataset]"
Why this level: "[what makes this response fit here vs. adjacent levels]"
```

The examples teach the classification — show reasoning, not just labels. For detailed calibration scale examples, consult `references/calibration-examples.md`.

### Step 4: Run Initial Analysis

Execute the analysis using the loaded context, quote rules, and calibration scale. This output is a **hypothesis**, not a final answer.

Structure findings as:
- Theme/finding name
- Strength of evidence (number of participants, consistency)
- Supporting quotes (with citations)
- Actionable implication for the business decision

### Step 5: Run Verification Pass

**Never skip this step.** The initial analysis always contains errors.

#### 5a. Quote Verification
For each quote used in findings:

| Quote | Status | Actual Wording | Location |
|-------|--------|---------------|----------|
| "..." | VERIFIED / PARAPHRASE / NOT FOUND | (if paraphrased) | [P## ~mm:ss] |

Remove NOT FOUND quotes. Replace PARAPHRASE quotes with actual wording.

#### 5b. Contradiction Check
For each participant, check if statements at different points conflict:
- Stated preferences vs. described behaviors
- Confidence followed by hedging
- Strong opinions that soften later

Flag contradictions — they often reveal the most important insights.

#### 5c. Confidence Assessment
Flag findings based on:
- Limited evidence (fewer than 3 participants)
- Mixed or unclear participant stances
- Single-source findings presented as themes

**State the sample scope once, in full, before any finding.** Write how many participants, how many distinct accounts or organizations they came from, and what is still pending. Per-finding hedges do not substitute for it. A reader who stops after the first line must already know what the sample can and cannot support.

Output a verification summary with flags and recommended revisions before presenting final findings.

## Output Format

Present final findings with this structure. The sample line comes first, above every finding.

```
**Sample:** N participants across M accounts. [What is pending, or "complete".] [PROVISIONAL if N < 3.]

## Finding: [Descriptive Name]
**Confidence:** HIGH / MEDIUM / LOW
**Evidence:** N participants (list IDs)
**Decision implication:** [What this means for the specific business goal]

### Supporting Evidence
- "[Quote 1]" — [P## ~mm:ss]
- "[Quote 2]" — [P## ~mm:ss]

### Caveats
- [Any contradictions, limited evidence, or participant-specific notes]
```

## Anti-Patterns to Avoid

- **"Users value reliability"** — Too generic. What specifically about reliability? In what context?
- **"22 people mentioned X"** — Counting keywords without interpreting signal strength
- **Presenting everything with equal confidence** — Flag uncertainty explicitly
- **Combining quotes from different participants** — Each quote must be single-source
- **Skipping verification** — First-pass analysis always has errors

## Additional Resources

### Reference Files
- **`references/calibration-examples.md`** — Worked examples of calibration scales for different analysis types (churn analysis, feature prioritization, satisfaction scoring)
