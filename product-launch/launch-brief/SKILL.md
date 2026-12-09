---
name: launch-brief
description: turn positioning and messaging outputs into a one-page B2B launch brief - tier and reason, target segment and trigger, one primary goal with a dated baseline and target, the approved launch claim with source tags, channels, budget, owners and a stop-or-scale rule. Picks the primary goal by launch motion (sales-led, cross-sell, product-led). Use before building a launch tracker or any launch asset.

---
# Launch Brief

Turns "we're shipping X next month" into a one-page decision document: what tier this is, who it's for, the single number it must move, what we're allowed to claim, and when we stop or scale.

---

## Why this exists

Most launch plans start with a task list. A long tracker makes a launch look busy even when nobody agreed on the goal or checked the claim. This skill makes the decisions first. The tracker comes later, in `launch-readiness`.

---

## Clarify first

Ask only for the inputs that would change the brief. If the user wants output now, use defaults and list them at the top.

- **Launch motion:** sales-led new logo, cross-sell to existing accounts, or product-led
- **Launch date:** anchors the timeline and the measurement windows
- **What is shipping:** the product change, availability and eligibility
- **Upstream outputs:** `positioning-canvas` and `messaging-house`, if they exist

---

## Framework

### Step A: Tier

| Tier | What it is | Effort |
|------|-----------|--------|
| 1 | New product, new market, platform change | 6–8 weeks, all teams, exec sponsor |
| 2 | Significant capability, integration, new plan | 3–4 weeks, owned channels + sales + CS |
| 3 | Improvement to an existing feature | 1 week, owned channels, in-app |
| 4 | Fix or minor change | Changelog only |

Write one sentence on *why* this tier. A tier sets the amount of work. It never lowers the standard for what you can claim publicly.

### Step B: Primary goal by motion

| Motion | Primary goal | Tracked alongside |
|--------|-------------|-------------------|
| Sales-led new logo | Qualified pipeline in the target segment | First-value action in trials, closed revenue on the sales-cycle timetable |
| Cross-sell / expansion | New qualified expansion pipeline from a frozen eligible-account cohort | Eligible-account activation, repeat use |
| Product-led | First-value action by target users | Repeat use, conversion to paid |

Rules:
- One primary goal. Everything else is a supporting metric.
- **Baseline** comes from a dated export `[M#]`. **Target** is a plan `[T]`. Any conversion forecast is `[H]`.
- Define "qualified" and the decision window before launch.
- For cross-sell, freeze the eligible-account list and record the opportunities already open. New pipeline excludes them.

### Step C: The launch claim

Copy only **external-ready** lines from `messaging-house`. If the canvas has zero Wins, comparative headlines stay internal and the launch leads with the capability line `[S#]`. Buyer outcomes tagged `[H]` go into a validation plan. They are not launch copy.

### Step D: Stop-or-scale rule

State the result at day 30 that triggers each outcome: scale (more budget or a wider release), hold, or stop.

---

## Output format

1. **Overview:** goal and how it ladders to company goals, tier + reason, why now
2. **Audience:** target segment, trigger, internal audiences (sales, CS, partners)
3. **Primary goal:** metric, definition, baseline `[M#]`, target `[T]`, window, owner
4. **First-value action:** the user action that proves the promise was delivered
5. **Launch claim:** approved lines with tags, plus the validation plan for `[H]` outcomes
6. **Channels and deliverables:** 3–5 channels, each tied to the segment
7. **Budget:** money and people
8. **Roles:** GTM owner, exec sponsor, product owner, stakeholders
9. **Stop-or-scale rule**
10. **Assumptions:** every default used

---

## Process

1. **Confirm what ships.** Availability and eligibility need a source (release notes, PM sign-off).
2. **Pick the tier** and write the reason.
3. **Pick the motion and primary goal** from the table. Pull a dated baseline.
4. **Define the first-value action** with product. If it isn't instrumented, flag it for readiness.
5. **Copy approved claims** from messaging. Move `[H]` outcomes into the validation plan.
6. **Choose channels** that reach the segment. Cut any channel you can't tie to it.
7. **Write the stop-or-scale rule.**

---


## When to use
- Any Tier 1–2 launch, before the tracker
- When leadership asks "what does success look like?"

## When NOT to use
- Tier 4 changelog items
- Before positioning exists on a new product (run `positioning-canvas` first)

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---------|-------------|-----|
| Three "primary" goals | Nobody chose | Use the motion table and pick one |
| Target with no baseline | No data pulled | Pull a dated export or mark the target `[T]` with "baseline pending" |
| Launch headline is a buyer outcome | `[H]` leaked from messaging | Lead with the capability line `[S#]` |

---

## Pairs well with
- **`messaging-house`:** source of approved claims
- **`launch-readiness`:** turns this brief into gates and a go/no-go
- **`launch-measurement`:** turns the primary goal into a metric contract
