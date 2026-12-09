---
name: positioning-canvas
description: Build a B2B positioning decision from a dated evidence packet. Checks every buyer need against the alternative the buyer already uses, promotes a need to "Win" only with a sourced incumbent gap plus buyer evidence, and outputs a positioning statement only when a Win exists. Otherwise outputs "pending validation" with the test that would settle it. Use before messaging, a launch brief or a battlecard.
---

# Positioning Canvas

Turns "what should we say about this product?" into a documented decision. You get who the product is for, what they use today, which needs the product wins on with evidence, and which needs belong to the incumbent.

Built on April Dunford's five positioning components, with one addition: a coverage check against the incumbent before any claim becomes positioning.

---

## Why this exists

Most positioning docs treat every feature as a differentiator. Sellers and buyers see through that fast. This skill makes a call on each buyer need and leaves a trail showing why each claim survived or didn't.

**An empty result is a valid result.** If no need earns a Win, the skill says so and hands you a test plan. It never invents an advantage to fill the template.

---

## The evidence packet (shared with `messaging-house` and `battlecard-builder`)

| ID | Source | URL | Date read | Type |
|----|--------|-----|-----------|------|
| S1 | ... | ... | ... | Vendor / Competitor / Analyst |
| B1 | ... | ... | ... | Buyer evidence: interview, call recording, observed task, named case study |

**Tags (used across all three skills)**
- `[S#]` capability or fact sourced to a public page
- `[B#]` buyer evidence: a real buyer said it, did it, or paid for it
- `[V]` verify: a fact about the incumbent the packet could not confirm
- `[H]` hypothesis: plausible, unsupported, internal-only
- `[SYN]` synthetic input created for an example. Never used as proof

---

## Framework

### Step A: Need coverage check

For each buyer need:

1. **Incumbent coverage.** Yes / Partial / No / `[V]`. Partial or No requires a cited gap in the incumbent's actual workflow. Absence from a page is `[V]`, not a gap.
2. **Our capability.** Sourced `[S#]` or missing.
3. **Buyer value.** Evidence `[B#]` that a buyer cares about the gap, or `[H]`.

| Verdict | Rule | Downstream use |
|---------|------|----------------|
| **Win** | Cited incumbent gap + sourced capability + buyer evidence `[B#]` | Positioning pillar, external messaging, battlecard answer |
| **Parity** | Incumbent covers it `[S#]` | Never a differentiator. "Works with" lines only |
| **Unproven** | Any of the three is `[V]` or `[H]` | Test list. Capability line may be stated as fact, outcome may not |
| **Segment-only** | Win holds for a defined subset of buyers, with `[B#]` from that subset | Qualifying question in the battlecard |
| **Incumbent win** | Incumbent has a sourced capability we lack | Concession line in the battlecard |

### Step B: The five components (from Win rows only)

1. **Competitive alternative:** what the buyer does if we don't exist
2. **Unique attributes:** Win rows only
3. **Value:** the outcome, in the buyer's words from `[B#]`
4. **Target customer:** who cares most, plus one "not for" line
5. **Market category:** head-to-head, subcategory, or companion layer

### Step C: Positioning statement (only if ≥1 Win)

> For [target customer] who [trigger], [product] is the [category] that [value, B#]. Unlike [alternative], it [Win attribute, S#].

**Swap test:** put the competitor's name in. If the statement is still true, rewrite it.

**If zero Wins:** output `Positioning statement: pending validation`, then a draft statement in an internal section tagged `[H]`. That draft never flows into messaging headlines or battlecard answers.

---

## Promotion test: Unproven → Win

1. Document the incumbent's current controls for the need (dated source).
2. Observe a real team on the incumbent complete the task. Record who approved, how the next person found it, and what broke.
3. Interview the two roles on each side of the handoff separately.
4. Run the same task with our product. Record the observed difference.
5. Ask the budget owner whether fixing the gap justifies the spend. Capture their words.
6. A second team with the same pattern strengthens the claim.

**Stays Unproven if:** the incumbent solves the task when used properly, or our product changes the workflow without reducing a problem the buyer cares enough to fix.

---

## Inputs needed (interview if missing)

1. Product + 2–3 public pages
2. Incumbent or alternative + its public pages
3. Buyer: role, company size, current stack
4. Any buyer evidence: calls, interviews, win-loss notes, named case studies
5. Play type: replace, add alongside, or new category

---

## Output format

1. Evidence packet table
2. Need coverage table with verdicts
3. Five components (or "no Win rows yet")
4. Positioning statement, or "pending validation" + internal `[H]` draft
5. Test list: one promotion test per Unproven row
6. Kill criterion: the finding that ends this positioning direction

---

## Process

1. **Build the packet.** 3–8 dated sources. Vendor pages prove "the product does X." They never prove "buyers value X."
2. **List 5–8 buyer needs.** Write needs from the buyer's job. "Know which screens are final" is a need. "Locked snapshots" is a feature.
3. **Run the coverage check.** Challenge every Partial: where is the cited gap?
4. **Assign verdicts.** Challenge every Win: where is the `[B#]`?
5. **Fill the components and statement, or mark pending.**
6. **Write the test list and kill criterion.**

---
## When to use
- Before a launch, messaging refresh, or new battlecard
- A product that sits alongside an incumbent and must earn a second budget line
- Interview take-homes: shows the reasoning behind the positioning

## When NOT to use
- Brand or tagline work (no buyer-need decision involved)
- Pricing and packaging decisions (use a pricing skill)
- When you already have win-loss data: start from `win-loss-analysis` and feed its findings in as `[B#]`

---

## Pairs well with
- **`messaging-house`**: turns Win rows into pillars and keeps Unproven rows internal
- **`battlecard-builder`**: turns Unproven rows into discovery paths and Incumbent-win rows into concessions
- **`hypothesis-tree`**: when the test list is long, commit to one Day-1 answer first

## Version
v1.0

## License
MIT License - Use freely, share widely, build upon it.
