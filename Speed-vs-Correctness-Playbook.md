# Speed vs Correctness Playbook

The answer to "how do you ship fast without mistakes" is: **match the review to the risk, keep PRs small, and move the safety net into CI and production.** Not every PR deserves 13 review rounds. The ones that touch numbers do.

---

## Risk tiers

| Tier | Examples | Gate before merge | Target time |
|---|---|---|---|
| Low | Copy, styling, docs, config, isolated UI | Tests + one model review | Minutes |
| Normal | Features, bug fixes, refactors | Self-pass + cross-model review, max 3 rounds | Under an hour |
| High | Money, totals, rates, calculations, migrations, deletes, auth, external sends, concurrency | Invariant written first, a test per failure mode, Claude + Codex, human look | As long as it takes |

- **You've done this:** boq-generator's AGENTS.md already has a "risky PRs" tier: concurrency, deletes, writes to rates or BOQ totals, external sends. Those PRs state the invariant before coding, test each failure mode, use real Postgres for locking, and get both Claude and Codex. Docs-only PRs are marked "Trivial — no adversarial pass needed".
- **What it's called:** risk-based review; tiered change management.
- **Why it worked:** review effort goes where a mistake costs the most.

Two lines to say:
- "If a PR needs more than three rounds, the issue was vague or the PR was too big, so I split it instead of looping."
- "Speed comes from small PRs, not from skipping checks."

---

## Getting to 10-20 PRs a day

- **Small PRs.** One change, one reason. Easier to review, easier to revert.
- **Parallel agents.** Several independent issues at once, each in its own git worktree and branch, while you review the one that's ready.
- **Automate the checks.** Tests, types, lint and the AI review run in CI or hooks, so nothing depends on remembering.
- **Templates.** A PR template and AGENTS.md mean every agent session starts with the same rules.
- **Batch the human part.** Review and merge in focused blocks instead of switching context all day.
- **Watch the cost.** Track tokens and time per PR; full cross-model loops only where the tier says so.

---

## When the numbers must be right

Besh: "a lot of numbers", "no mistakes", "mistakes have major consequences". How you protect them:

| Technique | What it does | Where you've done it |
|---|---|---|
| Golden tests | Real inputs with hand-checked outputs; any change that moves a number fails loudly | Rate accuracy benchmark against human-priced BOQs (boq-generator) |
| Reconciliation | Totals must equal the sum of their parts, and match the source | Lump sums counted in every total (boq-generator #370) |
| Edge cases on purpose | Rounding, currency, empty/null, duplicates, double counting, timezones, `<` vs `<=` | Adversarial self-pass checklist |
| Validate at the input | Reject bad data where it enters | AgriData's structured WhatsApp intake: numbered pest list, validated counts, real location pins |
| Refuse instead of guessing | Ambiguous input is blocked, not guessed | Parallel rate schedule blocked instead of picking a column (boq-generator #305) |
| Honest labelling | Estimated values are marked as estimates | Guessed quantities labelled (boq-generator #224) |
| Traceability | Every number traces to its source | Rate-source traceability (boq-generator); "every recommendation cites its source" (Extension Desk) |
| Guard dangerous writes | Scripts refuse to write to the wrong database | Supabase target guard (boq-generator #302) |

Line to use: **"In a numbers product, the worst bug is a wrong number that looks right."**

---

## Safety nets when there's no human reviewer

If a team removes human review, the safety moves to after the merge. Ask which of these they have; it's also a good question for the interview.

- Fast CI on every PR
- Preview deployment for every PR (you built this in Azure DevOps for the AakiTech website)
- Feature flags for anything risky
- One-click rollback or revert
- Error tracking and alerts (Sentry, structured logs)
- Monitoring of key numbers in production, so a wrong total is noticed in minutes, not weeks

---

## What you'd change in your own workflow for this role

- Cap the review loop at 3 rounds for normal PRs; past that, split or rewrite the issue.
- Keep the full Claude + Codex loop for the high tier only.
- Make PRs smaller, so more of them are low or normal tier.
- Run 2-4 agents in parallel on independent issues.
- Measure: PRs merged per day, rounds per PR, escapes to production.
