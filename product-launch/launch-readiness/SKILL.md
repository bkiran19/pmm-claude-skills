---
name: launch-readiness
description: >-
  Turn a launch brief into an owner-led tracker and a dated go,
  conditional-go or delay decision. Every gate needs evidence (a live test,
  approved asset or sign-off). Blocking gates cannot be overruled by a score,
  and an unchecked box counts as unknown. Includes a live access-to-first-value
  test and a narrower release path if a gate fails. Use 2 weeks and 2 days
  before launch.
---

# Launch Readiness

Turns the brief into the question that matters two days out: can an eligible buyer get access, complete the promised action, and get a correct answer from sales and support? If not, what do we release instead?

---

## Why this exists

Percentage-complete trackers hide the one thing that breaks a launch. A 92% score with broken tracking or an unapproved claim still adds up to a failed launch. In this skill, evidence decides each gate, and any failed blocking gate changes the decision.

---

## Framework

### Gates

| Gate | Blocking? | Evidence required `[E#]` |
|------|-----------|-------------------------|
| Product access and eligibility | Yes | Test account in each eligible plan reaches the feature |
| Access-to-first-value test | Yes | Someone outside the team completes the first-value action, recorded live |
| Analytics events | Yes | First-value and repeat-use events fire in staging with correct properties |
| Claims approval | Yes | Every external line traces to `messaging-house` with `[S#]` or `[B#]` |
| Sales walkthrough | Yes (sales-led, cross-sell) | Reps deliver the pitch and handle the top objection in a recorded session |
| Support walkthrough | Yes | Support answers the top 5 expected questions. FAQ published |
| Assets | No | Linked, approved file per deliverable |
| Channel setup | No | Emails loaded and test-sent, in-app message previewed, UTMs checked |
| Rollback plan | Yes (Tier 1) | Documented owner and steps |

### Rules
1. **Unchecked = unknown.** Unknown counts as failed for a blocking gate.
2. **Done needs a link.** A gate marked done without `[E#]` reverts to unknown.
3. **No score overrides a blocking failure.**
4. **A signed-off slide is not proof.** For access and first value, only a live test counts.

### Decision

| Decision | When |
|----------|------|
| **Go** | All blocking gates pass |
| **Conditional go** | A blocking gate fails, and a narrower release avoids it (smaller cohort, no public claim, design partners only) |
| **Delay** | A blocking gate fails and no narrower release avoids it |

Each decision names a **decision owner**, a date, and the **next check** for every open item.

---

## Inputs needed

1. `launch-brief` output
2. Deliverables list (the Reforge tracker's external and internal lists work well)
3. Owners and due dates
4. Current evidence for each gate

---

## Output format

1. **Tracker:** deliverable, owner, due date, priority, status, evidence link
2. **Dependency map:** dated, showing which items block others
3. **Gate table:** pass / fail / unknown, with `[E#]`
4. **Decision:** go / conditional go / delay, owner, date
5. **Blockers:** owner and next check for each
6. **Narrower release path:** what ships if a gate stays failed

---

## Process

1. **Build the tracker** from the brief's deliverables. Every row gets an owner and date.
2. **Map dependencies.** Claims approval blocks assets. Analytics blocks measurement. Walkthroughs block outreach.
3. **Run the T-14 check.** Mark every gate with evidence or as unknown.
4. **Run the live first-value test** with someone outside the launch team.
5. **Run the T-2 check** and make the decision.
6. **If conditional go,** write the narrower release path and the condition for full release.

---

## When to use
- T-14 and T-2 for Tier 1–2 launches
- Any time someone asks "are we ready?"

## When NOT to use
- Without a brief (no goal means no way to judge what's blocking)
- Engineering release readiness (QA and infra are separate)

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---------|-------------|-----|
| Everything green, launch fails on day 1 | Gates marked done without evidence | Enforce rule 2. Revert unlinked items |
| Support flooded on launch day | Walkthrough skipped for lower tiers | Keep the support gate blocking at every tier |
| Day-7 readout has no data | Analytics gate passed on a demo, not real events | Require staging event logs as `[E#]` |

---

## Pairs well with
- **`launch-brief`:** upstream goal, claim and first-value action
- **`launch-measurement`:** depends on the analytics gate
- **`meeting-prep-kit`:** prep the T-2 go/no-go meeting
