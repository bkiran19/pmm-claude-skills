---
name: launch-funnel-analysis
description: Build a 30/60/90-day launch funnel for each audience segment and channel - customer action, metric, metric type (reach, conversion, engagement), target, actuals and percent of target. Finds the first step that misses target, diagnoses why with tagged evidence, and assigns one fix per channel. Use after launch to find where the funnel breaks.
  
---

# Launch Funnel Analysis

Turns "the launch is behind target" into "the CSM channel loses accounts between first value and a qualified opportunity, so fix that handoff."

*Adapted from the funnel analysis template in Reforge's Product Marketing program.*

---

## Why this exists

A blended launch total tells you you're behind. It doesn't tell you which step to fix. Breaking each channel into customer actions shows the exact step where accounts drop out, so the fix targets that step.

---

## Framework

### Funnel rows

For each **audience segment / strategy**, and for each **activity** (channel):

| Column | Definition |
|--------|-----------|
| Measurement time frame | One-time (e.g., email send) or monthly |
| Customer action | What the buyer does at this step |
| Associated metric | Count or rate |
| Metric type | Reach, Conversion, or Engagement |
| Target | `[T]` |
| 30 / 60 / 90 actual | `[M#]`. Sums of weeks 1–4, 5–8, 9–12 |
| % vs target | Actual ÷ target |

### Status bands (team convention: replace with your own)
- ≥100%: on track
- 80–99%: watch
- <80%: break

### Rules
1. **Diagnose the first break in each channel.** Steps after it inherit the shortfall.
2. **Rates and counts both matter.** A rate on target with a count off target means the problem is upstream volume.
3. **Every diagnosis is `[H]`** until a test or interview confirms it `[B#]`.
4. **One fix per channel**, with an owner and a re-read date.

---

## Inputs needed

1. `launch-brief` goal and segments
2. Channel list from `launch-measurement`
3. Weekly exports per step `[M#]`
4. Targets per step `[T]`

---

## Output format

1. Funnel table per segment, with status bands
2. **Break list:** the first break in each channel
3. **Diagnosis + fix:** cause `[H]`/`[B#]`, fix, owner, re-read date
4. 60- and 90-day columns marked `pending` until data exists

---

## Process

1. **Write the funnel** before launch, using the targets from the brief.
2. **Fill 30-day actuals** from dated exports.
3. **Compute % vs target** and apply bands.
4. **Find the first break** per channel.
5. **Diagnose** with call notes, session recordings, CSM feedback.
6. **Assign one fix per channel.** Re-read at day 60.

---

## Worked example: Zeplin "Instant feedback with AI" (synthetic, day 30)

**Segment:** eligible enterprise accounts. **Goal:** $300K new qualified expansion pipeline. Exports dated Mar 12, 2027.

| Activity | Customer action | Metric | Type | Target | 30 actual | % | Status |
|----------|----------------|--------|------|--------|-----------|---|--------|
| CSM outreach | Account contacted | Accounts | Reach | 80 | 80 | 100% | on track |
| | Meeting held | Meeting rate | Conversion | 60% | 55% | 92% | watch |
| | Designer reaches first value | Accounts | Engagement | 40 | 38 | 95% | watch |
| | Qualified opportunity | Opps | Conversion | 10 | 6 | 60% | **break** |
| In-app | Announcement seen | Accounts | Reach | 300 | 230 | 77% | **break** |
| | Clicked "Try it" | Click rate | Conversion | 40% | 35% | 88% | watch |
| | First value | Accounts | Engagement | 70 | 52 | 74% | break |
| | Qualified opportunity | Opps | Conversion | 5 | 2 | 40% | break |
| Email | Delivered | Accounts | Reach | 180 | 180 | 100% | on track |
| | Opened | Open rate | Reach | 45% | 22% | 49% | **break** |
| | First value | Accounts | Engagement | 20 | 6 | 30% | break |

60 and 90 day: pending.

**Break list and fixes**

| Channel | First break | Diagnosis | Fix | Owner | Re-read |
|---------|------------|-----------|-----|-------|---------|
| CSM | First value → qualified opp | CSMs have no expansion offer to bring after first value `[H]`, consistent with 3 CSM call notes `[B1]` | AE joins the follow-up call within 7 days of first value | Sales enablement | Day 60 |
| In-app | Announcement seen | Shown only on dashboard. Most designers open screens directly `[H]` | Show on the screen view | PM | Day 60 |
| Email | Opened | Sent to all design leads, many inactive `[H]` | Send only to leads with a handoff in the last 14 days | Campaigns | Day 60 |

---

## When to use
- Day 30, 60, 90 after any Tier 1–2 launch
- When a launch misses its primary goal and nobody knows why

## When NOT to use
- Before launch data exists (write the funnel, then wait)
- Separating launch spikes from steady state (use `launch-spike-forecast`)

---

## Pairs well with
- **`launch-measurement`:** supplies the layers and channel list
- **`launch-spike-forecast`:** checks whether the trend holds after the launch spike
- **`hypothesis-tree`:** when a diagnosis needs more than one test
