---
name: messaging-house
description:
description: Turn a positioning-canvas output into a messaging house: umbrella message, 3 pillars, and for each pillar a capability line, buyer outcome and proof, each tagged with its source and release status. Capability lines with a source can go external. Outcome lines go external only with buyer evidence. Headline stays "pending" until positioning has a Win. Use after positioning-canvas and before web copy, launch briefs or sales decks.
---

# Messaging House

Turns a positioning decision into lines a website, deck or seller can use. Each line carries its source and a release status, so nobody ships an outcome claim the evidence doesn't support.

---

## Why this exists

Messaging is where unproven claims usually get through. A sourced feature ("locked snapshots") turns into an outcome ("no more rework") during copywriting, and then into a battlecard answer. This skill tracks every line from feature to outcome to proof, and labels each one external-ready or internal-only.

---

## Structure

```
UMBRELLA MESSAGE (headline)        status: External / Pending
│
├─ PILLAR 1
│   ├─ Capability line   [S#]      → External if sourced
│   ├─ Buyer outcome     [B#]/[H]  → External only with [B#]
│   └─ Proof point       [S#]/[B#] → named customer, metric, demo
├─ PILLAR 2 ...
└─ PILLAR 3 ...

PARITY LINES      "works with" statements, never differentiators
DO-NOT-SAY LIST   claims the packet cannot support
```

### Release rules

| Line type | External-ready when | Otherwise |
|-----------|--------------------|-----------|
| Umbrella message | Built from ≥1 Win row | "Pending validation" + internal `[H]` draft |
| Capability line | `[S#]` from a dated source | Cut |
| Buyer outcome | `[B#]` | Internal `[H]`, linked to its test |
| Proof point | Named customer, sourced metric, or demo | "Proof needed" |
| Comparative claim ("unlike X") | Win row with cited incumbent gap | Do-not-say list |

---

## Inputs needed

1. `positioning-canvas` output (packet, coverage table, verdicts, test list)
2. Audience for this house: buyer, user, or seller
3. Channel constraints: homepage hero, deck, email (affects length only)

---

## Output format

1. Umbrella message + status
2. Pillar table: capability / outcome / proof / tags / status
3. Parity lines
4. Do-not-say list with the reason for each
5. Upgrade path: which test promotes which `[H]` line

---

## Process

1. **Pick 3 pillars** from Win rows. If there are none, pick the 3 Unproven rows with the strongest capability sources and label the house "internal."
2. **Write capability lines** in plain language. One sourced fact per line.
3. **Write outcome lines** in the buyer's words. Tag `[B#]` or `[H]`.
4. **Attach proof.** A vendor page proves a capability, never an outcome.
5. **Write parity lines** from Parity and Incumbent-win rows.
6. **Write the do-not-say list.** Every `[V]` comparison goes here.
7. **Map each `[H]` line to its test** from the canvas.

---
---

## When to use
- After positioning, before any copy is written
- Messaging refresh when sales says the deck "overclaims"
- Handing messaging to agencies or writers who don't know what's proven

## When NOT to use
- Without a positioning output (run `positioning-canvas` first)
- Copy polish on approved messaging (use a copy scorer)

---

## Pairs well with
- **`positioning-canvas`**: upstream source of verdicts and tests
- **`battlecard-builder`**: uses the do-not-say list as landmines to avoid

## Version
v1.0

## License
MIT License - Use freely, share widely, build upon it.
