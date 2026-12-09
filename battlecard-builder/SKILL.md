---
name: battlecard-builder
description: Build a seller-ready competitive battlecard from positioning-canvas and messaging-house outputs. Answers only with claims that survived validation, turns unproven claims into discovery paths, states where the incumbent is the right answer, and ends in a small pilot when the buyer confirms a gap. Use for replacement deals and "why pay for both?" companion deals.
---

# Battlecard Builder

Turns positioning and messaging into a one-page guide a seller can use mid-call. The guide covers when to engage, what to ask, what to say, what to concede, and what to propose next.

---

## Why this exists

Most battlecards are lists of reasons the competitor is bad. Buyers on the incumbent tool know when a claim is wrong, and one wrong claim costs the seller the deal. This skill limits answers to validated claims, turns everything else into questions, and gives the seller a clear exit when the incumbent already solves the problem.

---

## Structure

| Section | Source | Rule |
|---------|--------|------|
| 1. When this card applies | Canvas: target customer, play type | One sentence on deal shape |
| 2. Qualify first | Segment-only + Unproven rows | 3–5 discovery questions, tagged `[H]` until tested on calls |
| 3. The core question | Buyer's likely objection | Answer path branches on discovery answers |
| 4. What we can say | Messaging: external-ready lines only | Every line tagged `[S#]` or `[B#]` |
| 5. Where they're the right answer | Parity + Incumbent-win rows | Stated plainly. Builds trust |
| 6. Landmines | Messaging do-not-say list | What not to claim, and why |
| 7. Next step | Canvas test list | A scoped pilot tied to the buyer's own workflow |

---

## Inputs needed

1. `positioning-canvas` output
2. `messaging-house` output
3. Deal shape: replace or add alongside
4. Any call notes or objections heard (become `[B#]`)

---

## Output format

One page, seven sections above. Discovery questions and branch outcomes stay tagged `[H]` until a seller has used them on real calls and logged the answers.

---

## Process

1. **Write the deal shape** in one sentence.
2. **Turn each Unproven row into a discovery question** about the buyer's current workflow. Ask what they do today. Don't ask whether they'd like our feature.
3. **Branch the core question.** If the buyer's workflow already works, the seller recommends staying with it. If the buyer names a gap, the seller proposes a small test.
4. **Copy external-ready lines only** from messaging.
5. **Write concessions** from Parity and Incumbent-win rows.
6. **Copy landmines** from the do-not-say list.
7. **Scope the pilot:** one workflow, one team, one success measure the buyer defines.

---

## When to use
- Competitive deals against an incumbent or a "do nothing" alternative
- Companion deals where the buyer asks "why pay for both?"
- Sales kickoff prep

## When NOT to use
- Before positioning exists (run `positioning-canvas` first)
- Analyst briefings or RFIs (different audience, different format)

---

## Pairs well with
- **`positioning-canvas`**: pilot results return as buyer evidence and can promote Unproven rows
- **`messaging-house`**: source of external-ready lines and landmines
- **`meeting-prep-kit`**: prep a specific call using this card
