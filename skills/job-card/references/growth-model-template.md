# <Product> growth model

Status: DRAFT · Last updated: <YYYY-MM-DD> · Job card: `jobs/<job-name>.md`
Every baseline is labelled Verified (query path in the row) or Unverified.

## North Star
The customer behavior that is the closest proxy for value delivered. Revenue is the output, never the North Star.

**North Star:** <metric, with time window>

| Test | Answer |
|---|---|
| Increments when a customer gets the job on the card done | |
| An absolute number, not a ratio or a percentage | |
| Represents the full funnel (acquired, activated, retained all count) | |
| Simple and memorable for the whole company | |
| Can it backfire? Name the way, and the guardrail metric | |

## Drivers
Customer behaviors, not work units. A driver is often a ratio. Work backward from the North Star.

| Driver | Baseline | Source / query | Can it get really big? | Self-sustaining? | Input the team moves, or output? | Built to do it well? | Key driver? | Owner | Target |
|---|---|---|---|---|---|---|---|---|---|

Keep 1 to 3 key drivers. Revisit every 3 months.

## Rate-limiting step
The one key driver that, improved, makes the whole system run faster.

| Key driver | Poor against which benchmark? | Could it 10x? | Would doubling it double the business? |
|---|---|---|---|

**Rate-limiting step:** <driver>, because <one sentence>.

## Nuance metrics (max 6, reviewed weekly)
| Metric | Acceptable range | The failure it catches |
|---|---|---|

## Specialised
- **Habituation threshold** (repeat-use products): the early behavior pattern that separates retained from churned. <pattern, or the query that will find it>
- **Balance metric** (marketplaces): the number that says supply-constrained or demand-constrained. <metric, or n/a>

## Rollout
| Moment | The question asked | Who asks | Cadence |
|---|---|---|---|
| Quarterly goals | Which key driver does this objective move? | | |
| PRD / pitch review | `Driver:` line present and is it the rate-limiting step? If not, why does it jump the queue? | | |
| Status meetings | | | |
