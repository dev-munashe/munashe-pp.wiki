# Joburg Dev Role: First 90 Days

A plan for the 3-month probation. Use it in the interview to answer "what would you do first?", then rewrite it once you know the product.

---

## Days 1-14: learn and ship small

- Run the product locally and use it the way field staff and directors do.
- Read the codebase's agent rules (or write a first AGENTS.md if there isn't one) and the CI setup.
- Ship small, low-risk PRs from day one: copy, UI fixes, tests around existing numbers.
- Write down which numbers matter most and where they come from.

**Success:** several merged PRs a day; you can explain the main data flow.

## Days 15-45: reach full pace

- Run 2-4 agents in parallel on independent issues.
- Use risk tiers so low-risk PRs move in minutes and high-risk ones get the full loop.
- Add golden tests and reconciliation checks around the most important numbers.
- Agree with the directors how they want updates.

**Success:** 10-20 PRs a day at the agreed quality; no number-related escapes.

## Days 46-90: own an area and improve the system

- Own one area of the product end to end.
- Propose one automation that makes the whole team faster (for example: risk-based AI review in CI, or a shared AGENTS.md).
- Track your own numbers: PRs merged, review rounds, bugs found after merge.

**Success:** directors trust you with their requests directly; you can show what you shipped and what you improved.

---

## Probation review: what to bring

- PRs merged, by risk tier
- Bugs found after merge, and what changed so they can't recur
- One process improvement and its effect
- What you want to own next
