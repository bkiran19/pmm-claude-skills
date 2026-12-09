---
name: launch-measurement
description: Set a prelaunch metric contract, then produce day-7 and day-30 launch readouts by segment and channel. Reports reach, first-value action, repeat use, qualified pipeline and revenue as separate layers, with baseline, target, actual, source and extraction date for each. Missing values stay pending. Each readout ends with a continue, change or stop call per channel. Use before launch and at day 7, day 30 and the sales-cycle review.
  
---

# Launch Measurement

Turns "the launch went well" into a table a CFO would accept. Each metric is defined before launch, sourced to a dated export, and split so traffic never passes as customer value.

---

## Why this exists

Launch-day traffic shows that people saw the launch. It doesn't show that they got value or that the launch created demand that lasts. This skill measures each layer separately and puts every channel decision on the record.

---

## Framework

### The metric contract (set before launch)

| Layer | Example metric | Notes |
|-------|---------------|-------|
| Reach | Eligible accounts reached | Denominator = frozen cohort |
| First value | Accounts completing the first-value action | Definition from `launch-brief` |
| Repeat use | Accounts using the feature in 2+ separate weeks | Separates curiosity from adoption |
| Pipeline | New qualified pipeline (count and value) | Excludes opportunities open at baseline |
| Revenue | Closed-won from launch pipeline | Reviewed on the historical sales-cycle date |
| Retention | Cohort retention and churn | Day 90+. Day 30 is too early |

Each row: definition, data source, owner, baseline `[M#]`, target `[T]`, observation window.

### Formulas (cohort reporting)
- **Activation rate** = accounts reaching first value ÷ accounts reached
- **Retention rate** = (retained customers ÷ customers at cohort start) × 100
- **Churn rate** = (customers lost ÷ customers at period start) × 100
- **LTV** = ARPU × retention rate × retention period. Report by segment, and only once 2+ retention periods exist

### Rules
1. Every actual cites an export and its date `[M#]`.
2. A target is a plan `[T]`. A projection is `[H]`.
3. A layer with no data yet is `pending`, with the date of the next read.
4. Report by segment and by channel. Blended totals hide what worked.
5. Every readout ends with a decision per channel: continue, change or stop.

---

## Inputs needed

1. `launch-brief` (primary goal, first-value action, cohort, stop-or-scale rule)
2. `launch-readiness` decision (any narrower release changes the denominator)
3. Dated exports from product analytics and CRM

---

## Output format

1. **Metric contract** (prelaunch)
2. **Day-7 readout:** reach, first value, early pipeline. Mark the rest pending
3. **Day-30 readout:** all layers to pipeline, by segment and channel
4. **Channel decisions:** continue / change / stop, with the reason
5. **Stop-or-scale call** against the brief's rule
6. **Next reads:** dates for revenue, retention and LTV

---

## Process

1. **Write the contract** before launch. Freeze the cohort.
2. **Confirm the analytics gate passed.** If it didn't, list the manual fallback (such as CRM logging).
3. **Day 7:** pull exports, fill the table, mark pending layers.
4. **Day 30:** full readout by segment and channel. Separate new pipeline from baseline opportunities.
5. **Make the call** against the stop-or-scale rule.
6. **Schedule** the revenue review (historical cycle length) and the retention read (day 90).

---

## When to use
- Before launch (contract), then at day 7, day 30 and the sales-cycle review
- Quarterly launch retros across several launches

## When NOT to use
- Ongoing marketing dashboards (this skill measures one launch)
- Attribution modeling across all channels

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---------|-------------|-----|
| Pipeline looks huge | Baseline opportunities counted | Exclude opportunities open at cohort freeze |
| "Launch worked" on traffic alone | Layers blended | Report first value and pipeline separately |
| LTV reported at day 30 | Too few retention periods | Mark pending until 2+ periods exist |

---

## Pairs well with
- **`launch-brief`:** source of the goal and stop-or-scale rule
- **`launch-readiness`:** a narrower release changes the denominator
- **`positioning-canvas`:** validated outcomes come back as `[B#]`
