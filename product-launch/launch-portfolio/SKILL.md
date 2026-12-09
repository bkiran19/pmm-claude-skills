---
name: launch-portfolio
description: Plan a quarter of B2B launches as one portfolio -  score each launch into Tier 1, 2 or 3 with a rubric, check total PMM capacity, flag date conflicts, and output the deliverables each tier requires with lead, partner and timing. Every one-line value message must trace to approved messaging or be marked draft. Use at quarterly planning or when the roadmap changes.

---

# Launch Portfolio

Turns a roadmap into a launch calendar the team can actually deliver. You get a tier for every launch with the reason, a capacity check, conflicts to resolve, and the deliverables each tier requires.

*Adapted from the launch planning templates in Reforge's Product Marketing program.*

---

## Why this exists

Tiering by gut feel turns every launch into a Tier 1. The team spreads thin, and the launches that matter get the same effort as minor updates. This skill scores each launch, caps Tier 1, and checks the plan against the hours you actually have.

---

## Framework

### Step A: Tier rubric (score 1–3 each)

| Criterion | 3 | 2 | 1 |
|-----------|---|---|---|
| Customer impact | Changes a core workflow for most of the base | Matters to one segment | Minor improvement |
| Differentiation | Win row in `positioning-canvas` | Closes a known gap (parity) | No competitive angle |
| Revenue | New SKU, pricing or packaging change | Supports expansion or retention | No revenue link |
| New audience | Opens a new persona or market | Deepens an existing persona | Same users, same use |

| Total | Tier | Splash | Typical volume |
|-------|------|--------|----------------|
| 10–12 | 1 | Big | 2–3 per year |
| 7–9 | 2 | Medium | 6–12 per year |
| 4–6 | 3 | Small | 20+ per year |

**Overrides**
- A pricing or packaging change is at least Tier 2.
- More than 3 Tier 1 launches in a year: downgrade the lowest scores, or move dates.
- A launch can't be Tier 1 if its differentiation score depends on an Unproven row.

### Step B: Capacity check

Estimate PMM hours per tier from your own past launches. Starting heuristics `[H]`: Tier 1 ≈ 120 hrs, Tier 2 ≈ 50 hrs, Tier 3 ≈ 8 hrs. Compare the monthly total with the PMM hours you have.

### Step C: Conflicts

Flag these:
- Two Tier 1 launches within 4 weeks of each other
- A Tier 1 or 2 launch in the same week as a major event, holiday or freeze
- One persona targeted by 3+ launches in a month

### Step D: Deliverables by tier

| Category | Deliverable | Lead | Tier 1 | Tier 2 | Tier 3 | Timing |
|----------|------------|------|--------|--------|--------|--------|
| Strategy | Pricing + packaging decision | PMM | Yes | If needed | If needed | T-4 wks |
| Strategy | Success metrics (`launch-brief`) | PMM | Yes | Yes | No | T-4 wks |
| Strategy | Positioning + messaging | PMM | Full house | Messaging card | Messaging card | T-3 wks |
| Strategy | Competitive messaging | PMM / Enablement | Yes | Yes | No | T-3 wks |
| Beta | Beta participants + customer quote | PMM / PM | Yes | If needed | No | T-6 wks |
| External | Help center page | Support | Yes | Yes | Yes | T-1 wk |
| External | Web page / landing page | PMM / Web | New LP | Update page | If needed | Launch |
| External | Customer + prospect email | Campaigns | Yes | If needed | Newsletter | Launch |
| External | In-app message | PMM / PM | Yes | Yes | If needed | Launch |
| External | Blog, webinar, press or analyst update | PMM | Yes | If needed | No | Launch to T+3 wks |
| Enablement | Training, pitch deck, one-pager, demo script | Enablement | Yes | Yes | If needed | T-1 wk |
| Internal | Slack announcements, enablement newsletter | PM / PMM | All | All | #newfeature | Launch |
| Internal | GTM or company all-hands | PMM | Yes | If needed | No | T-1 wk |
| Post-launch | Funnel + adoption readout | PMM / Analytics | Yes | Yes | Adoption only | T+1 to T+4 wks |

---

## Inputs needed

1. Roadmap items with estimated dates
2. Product area, personas and segments for each
3. `positioning-canvas` verdicts, if any exist
4. PMM hours available per month
5. Known events, holidays and code freezes

---

## Output format

1. **Portfolio table:** quarter, launch, tier, score, date, one-line value message + tag, product area, personas, segments, PMM owner, EPD owner, status
2. **Capacity check** by month
3. **Conflicts** with a proposed fix for each
4. **Deliverables matrix** for each Tier 1–2 launch

---

## Process

1. **List every roadmap item** customers should hear about.
2. **Score each one.** Challenge every 3, since 3s should be rare.
3. **Apply the overrides.**
4. **Write the one-line value message.** Copy it from approved messaging `[S#]`/`[B#]`, or mark it `draft`.
5. **Run the capacity check.** If a month is over capacity, move a date or drop a launch to the tier below.
6. **Flag conflicts** and propose fixes.
7. **Attach the deliverables matrix** to each Tier 1–2 launch.

---

## Worked example: Zeplin H1 2027 (synthetic)

All launches, dates and scores are `[SYN]`. Capacity: 1 PMM, about 110 launch hours per month.

| Launch | Impact | Diff. | Rev. | Aud. | Score | Tier | Date | Value message |
|--------|--------|-------|------|------|-------|------|------|---------------|
| Instant feedback with AI | 2 | 2 | 2 | 2 | 8 | 2 | Feb 10 | "Get instant feedback with AI on your designs in Zeplin." `[S1]` |
| Delivery workspace for PMs | 3 | 2* | 3 | 3 | 11 → **2** | 2 | Mar 3 | draft |
| Version Diff refresh | 1 | 1 | 1 | 1 | 4 | 3 | Feb 17 | draft |
| Teams notifications v2 | 1 | 1 | 1 | 1 | 4 | 3 | Mar 10 | "Design change notifications in Microsoft Teams." `[S2]` |
| New Enterprise plan | 2 | 1 | 3 | 1 | 7 | 2 | Apr 7 | draft (pricing override) |

\* Differentiation rests on an Unproven row, so the launch can't be Tier 1 and drops to Tier 2.

**Capacity check**

| Month | Launches | Hours | Available | Status |
|-------|----------|-------|-----------|--------|
| Feb | T2 + T3 | 58 | 110 | OK |
| Mar | T2 + T3 | 58 | 110 | OK |
| Apr | T2 | 50 | 110 | OK |

**Conflicts**
- AI feedback (Feb 10) and Delivery workspace (Mar 3) both target design leads within 3 weeks. Fix: lead Delivery workspace with PMs, and send design leads one combined email.

---

## When to use
- Quarterly planning
- When the roadmap changes and someone asks "does this still fit?"

## When NOT to use
- Planning one launch in depth (use `launch-brief`)
- Engineering roadmap prioritization (use `prioritization`)

---

## Pairs well with
- **`launch-brief`:** one per Tier 1–2 launch
- **`launch-messaging-card`:** fills the value message for Tier 2–3 launches
- **`positioning-canvas`:** its verdicts feed the differentiation score
