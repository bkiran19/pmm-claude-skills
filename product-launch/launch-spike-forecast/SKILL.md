---
name: launch-spike-forecast
description: Separate one-time launch spikes (marketing, external, product) from steady state, check the steady-state trend has settled, then forecast year 1 against the launch goal. Weekly raw data, spike removal, percent change, monthly roll-up, growth-rate forecast and cumulative gap. The growth rate is always a tagged hypothesis with its basis. Use from week 8 onward to answer "will this launch hit its annual goal?"
  
---

# Launch Spike Forecast

Turns a launch chart with a big week 1 into an honest answer: what the launch produces after the spikes are removed, and whether that rate reaches the annual goal.

*Adapted from the launch performance evaluation template in Reforge's Product Marketing program.*

---

## Why this exists

Week 1 always looks great. If you forecast from raw data, the announcement spike gets projected across the whole year. This skill removes each spike, checks the remaining trend has settled, and only then forecasts.

---

## Framework

### Step A: Raw data
Weekly contributions to the goal metric, W1–W12 `[M#]`. Weekly change % = (this week − last week) ÷ last week.

### Step B: Label and remove spikes

| Spike type | Examples | Segment by |
|-----------|----------|-----------|
| Marketing | Announcement email, in-app blast, webinar | Firmographic, acquisition channel, landing page |
| External | Press, conference, competitor news, holiday | Firmographic, channel, timing / cohort |
| Product | Feature-flag rollout, pricing change, bug fix | Channel, timing / cohort, feature used |

**Steady state** = raw − sum of labeled spikes. Every spike needs a name and a segment that isolates it.

### Step C: Settle check
After the first ~4 weeks, steady-state weekly change should stay within a narrow band (team convention, e.g., ±15%). If it doesn't, keep segmenting. A spike is still hidden.

### Step D: Forecast
- M1, M2, M3 = sums of steady-state weeks 1–4, 5–8, 9–12
- M4 onward = previous month × (1 + monthly growth rate)
- Growth rate is `[H]` and must state its basis (past launch, category trend, steady-state slope)
- Cumulative total = running sum. **Gap** = annual goal − M12 cumulative

---

## Inputs needed

1. Goal metric and annual goal `[T]` from `launch-brief`
2. 12 weeks of raw weekly data `[M#]`
3. Calendar of launch activities and external events
4. Segmented exports to isolate each spike

---

## Output format

1. Weekly table: raw, spikes, steady state, % change
2. Settle check: pass / fail
3. Forecast table: M1–M12, cumulative
4. Gap to goal + the growth rate needed to close it
5. Decision: on track / close the gap with ___ / reset goal

---

## Process

1. **Pull 12 weeks** of the goal metric.
2. **Mark every activity and event** on the calendar.
3. **Isolate each spike** by segment and subtract it.
4. **Run the settle check.**
5. **Roll up M1–M3** and forecast M4–M12 with a tagged growth rate.
6. **Compute the gap** and the growth rate that would close it.
7. **Make the call.**

---

## Worked example: Zeplin "Instant feedback with AI" (synthetic)

**Metric:** designers completing the first-value action per week. **Y1 goal:** 1,200 `[T]`.

| | W1 | W2 | W3 | W4 | W5 | W6 | W7 | W8 | W9 | W10 | W11 | W12 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Raw `[M6]` | 40 | 22 | 18 | 16 | 30 | 15 | 15 | 16 | 16 | 17 | 17 | 18 |
| Spike: in-app blast (marketing) | 24 | 6 | | | | | | | | | | |
| Spike: conference demo (external) | | | | | 14 | | | | | | | |
| **Steady state** | 16 | 16 | 18 | 16 | 16 | 15 | 15 | 16 | 16 | 17 | 17 | 18 |
| % change | n/a | 0% | 13% | −11% | 0% | −6% | 0% | 7% | 0% | 6% | 0% | 6% |

**Settle check:** pass. W5–W12 stays within ±7%.

**Forecast** (monthly growth 3% `[H]`, based on the W8–W12 steady-state slope)

| | M1 | M2 | M3 | M4 | M5 | M6 | M7 | M8 | M9 | M10 | M11 | M12 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Steady state | 66 | 62 | 68 | 70 | 72 | 74 | 77 | 79 | 81 | 84 | 86 | 89 |
| Cumulative | 66 | 128 | 196 | 266 | 338 | 412 | 489 | 568 | 649 | 733 | 819 | 908 |

**Gap:** 1,200 − 908 = **292 designers** short.

**Call:** Close the gap with the in-app fix from `launch-funnel-analysis`. Re-forecast at week 16. If steady state stays under 20 per week, reset the goal at the Q2 review.

---

## When to use
- Week 8+ after a Tier 1–2 launch
- Board or QBR question: "will this launch hit its number?"

## When NOT to use
- Fewer than 8 weeks of data (too early to settle)
- Diagnosing which funnel step breaks (use `launch-funnel-analysis`)

---

## Pairs well with
- **`launch-measurement`:** supplies the goal metric and exports
- **`launch-funnel-analysis`:** suggests the fix that closes the gap
- **`mckinsey-charts`:** plot raw vs steady state as a stacked chart
