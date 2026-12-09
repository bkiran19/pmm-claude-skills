---
name: launch-messaging-card
description: Build a one-page messaging card for a single Tier 2 or 3 launch -  job to be done, persona, existing solution, pain points, value prop, pillars, proof, use cases, enabling features, copy blocks and differentiation by competitor. Every proof point and competitor claim needs a dated source or stays internal. Use when a launch is too small for a full messaging house.
  
---

# Launch Messaging Card

A lighter version of `messaging-house`, sized for one feature launch. One page gives sales, CS, web and campaigns the same story with the same proof.

*Adapted from the launch messaging template in Reforge's Product Marketing program.*

---

## Why this exists

Feature launches usually ship with a headline and nothing behind it. Competitor cells fill up with "doesn't have it," and nobody checks. This card keeps the template short and requires a source behind every differentiation claim.

---

## Structure

| Row | What goes in it | Evidence rule |
|-----|----------------|---------------|
| Launch name / tier | From `launch-portfolio` | n/a |
| Background | Market or persona context | `[S#]` or `[B#]` |
| JTBD | "When I ___, I want to ___, so I can ___" | `[B#]` or `[H]` |
| Persona(s) | Primary, secondary | n/a |
| Existing solution | What they do today | `[B#]` or `[H]` |
| Pain points | 2–3, in the buyer's words | `[B#]` or `[H]` |
| Value prop | One headline sentence | Capability-led if outcomes are `[H]` |
| Value pillars | 2–3 | Each maps to an enabling feature |
| Proof points | Metrics, customer quotes | `[B#]` only. Otherwise "proof needed" + owner + date |
| Use cases | 2–4 concrete situations | n/a |
| Enabling features | Features under each pillar | `[S#]` |
| Copy blocks | 1 sentence, 1 paragraph | Built only from tagged rows |
| Differentiation | One row per competitor | `[S#]` dated, or `[V]` and internal-only |

### Rules
1. "Competitor doesn't have it" needs a dated competitor source. Absence from their website counts as `[V]`.
2. Copy blocks can't contain an `[H]` outcome.
3. If a proof cell is empty, the copy leads with capability.

---

## Inputs needed

1. Launch name, tier, ship date
2. Release notes or PRD
3. Any beta feedback, quotes, usage data
4. 2–3 competitors and their relevant public pages

---

## Output format

The card as one table, then a **do-not-say** list and a **proof plan** (who collects which proof by when).

---

## Process

1. **Fill context rows** from research and beta. Tag each one.
2. **Write pillars** that map one-to-one to enabling features.
3. **Fill proof.** Leave a cell empty rather than inventing proof.
4. **Write copy blocks** from tagged rows only.
5. **Fill differentiation.** Check each competitor page and date the check.
6. **Write the do-not-say list and proof plan.**

---

## Worked example: Zeplin "Instant feedback with AI" (synthetic)

| Row | Content | Tag |
|-----|---------|-----|
| Launch / tier | Instant feedback with AI, Tier 2, Feb 10, 2027 | `[SYN]` |
| JTBD | When I finish a screen, I want to catch issues before handoff, so developers don't come back with questions | `[H]` |
| Persona | Product designers (primary), design leads (secondary) | |
| Existing solution | Peer review in Figma comments and Slack threads | `[H]` |
| Pain points | Review waits on a busy lead. Issues surface after dev starts | `[H]` |
| Value prop | Get instant feedback with AI on your designs in Zeplin. | `[S1]` |
| Pillars | 1. Feedback before handoff. 2. Feedback where developers already look | |
| Proof | Proof needed: 1 design-partner quote. Owner: PMM. Due Jan 27 | |
| Use cases | Final check before "ready for dev." Self-review for junior designers | `[H]` |
| Enabling features | Instant feedback with AI `[S1]`. Locked snapshots `[S2]` | |
| 1 sentence | "Get instant feedback with AI on your designs before you hand them off in Zeplin." | |
| Paragraph | "Zeplin now gives instant AI feedback on your designs. Run it on a final screen, review the notes, then lock the snapshot developers will build from." | `[S1][S2]` |
| vs Figma | Figma AI capabilities for design review not checked | `[V]` internal |

**Do-not-say:** "Replaces design review." "Catches every issue." "Figma has no AI review."

**Proof plan:** 5 design partners run the feature from Jan 13. PMM collects 1 quote and 1 usage stat by Jan 27. If nothing comes in, launch with capability copy only.

---

## When to use
- Tier 2–3 launches
- Refreshing messaging for one feature

## When NOT to use
- Tier 1 launches or new products (use `positioning-canvas` + `messaging-house`)

---

## Pairs well with
- **`launch-portfolio`:** supplies tier and value message
- **`battlecard-builder`:** differentiation rows feed it once they're sourced
- **`launch-readiness`:** the claims-approval gate checks this card
