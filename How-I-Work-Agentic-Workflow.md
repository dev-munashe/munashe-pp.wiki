# How I Work: Agentic Workflow

I run agents inside a process I designed: issues drive the work, written rules guide the agents, and a second model reviews every PR before it ships.

The one-line version: **"I don't prompt and hope. I give the agent the context and the rules, and I make a different model try to break its work."**

---

## The loop

```mermaid
flowchart TD
    M["Milestone"] --> S["Agent ranks issues by urgency and dependency"]
    S --> I["Pick issue, read it and its comments"]
    I --> C["Session-start checks from AGENTS.md"]
    C --> B["Build + run full test suite"]
    B --> A["Adversarial self-pass"]
    A --> R["Fresh-context review by a different model (Codex)"]
    R -->|blockers| B
    R -->|clean| K["One consolidated PR comment"]
    K --> H["Human approves and merges"]
    H --> D["Merge to master = CI deploy"]
```

The loop between build and review isn't a fixed number of rounds. Most PRs settle in about 2. Hard ones have taken 13 or more. Risky PRs get extra steps (see [[Speed vs Correctness Playbook]]).

---

## Step by step, with the anchor pattern

### 1. Plan from the milestone

- **You've done this:** you ask the agent to scan the milestone's issues, rank them by urgency, and order the ones that depend on each other.
- **What it's called:** planning and sequencing; dependency ordering.
- **Why it worked:** the agent spends its effort on the right thing first, and you don't block yourself.
- **What's next:** pull several independent issues at once and run them in parallel (git worktrees).

### 2. Session-start checks

- **You've done this:** AGENTS.md in boq-generator and extension-desk makes every session check the real date, read the issue, check open PRs so work isn't duplicated, read the docs for that area, and re-run all of this on every task switch.
- **What it's called:** context engineering; encoded team conventions.
- **Why it worked:** agents forget everything between sessions. Written rules give every session the same start, and stop stale context from an earlier task leaking into a new one.
- **What's next:** hooks that enforce the checks automatically, so they don't depend on the agent remembering.

### 3. Sketch before coding

- **You've done this:** for anything bigger than a small fix, the agent writes what the change does, touches and assumes, and you confirm before code is written.
- **What it's called:** design before implementation; a lightweight design review.
- **Why it worked:** a wrong plan is cheap to fix in five lines and expensive to fix in five hundred.

### 4. Tests as the source of truth

- **You've done this:** full suite before every push (`npx vitest run`, `uv run pytest`). The rule: never weaken a test to make a fix pass. If a fix seems to need that, stop and check against the issue.
- **What it's called:** test as specification; regression protection.
- **Why it worked:** agents will "fix" a failing test by loosening it. The rule closes that door.

### 5. Adversarial self-pass

- **You've done this:** before review, the agent asks: what would still pass if the feature were deleted? Which PR claims don't match the code? Which states do the tests never construct (empty, boundary, `<` vs `<=`, the unpriced item)?
- **What it's called:** testing the tests; mutation-style thinking.
- **Why it worked:** it catches tests that pass without proving anything.

### 6. Fresh-context, cross-model review

- **You've done this:** Codex (or a new Claude session) gets only the PR and the issue, and none of the author's conclusions. It reports real problems with file, line, a concrete case, and blocking vs discussion.
- **What it's called:** independent review; reviewer diversity.
- **Why it worked:** the same model shares its own blind spots. On auto-tuck-shop #417 Codex found two blockers a Claude reviewer missed; on #414 Claude found what three fresh passes missed. Diversity is what helps, not one "better" model.

### 7. One consolidated comment

- **You've done this:** after the fixes, one PR comment says what each review attacked, found, fixed and left.
- **What it's called:** an audit trail.
- **Why it worked:** anyone, including a director or a future you, can see why the PR is safe without reading every round.

### 8. Human gate, then merge

- **You've done this:** agents never merge. A person approves; merging to master is the deploy through GitHub Actions and Vercel. No manual production deploys.
- **What it's called:** human-in-the-loop; merge-as-deploy; continuous delivery.
- **Why it worked:** the same principle you built into Extension Desk: the agent drafts, guardrails check it, and a person decides.
- **What's next:** in a team with no human review, the gate moves to CI checks, feature flags and rollback. See [[Speed vs Correctness Playbook]].

---

## Rules that make it senior, not vibe coding

- **Docs change in the same PR as the code.** Stale docs make the next agent plan against a system that no longer exists.
- **Invariants are written down** where every agent reads them. Examples from boq-generator: service jobs bypass the credit gate; only production may register with Inngest; every admin route calls the admin guard.
- **Know how a fix works, not just that it's green.** A PR that can't explain why it works isn't ready.
- **Measure the process.** `escaped-pre-review` marks a blocker your own pass should have caught; `regression` names the PR that introduced a bug. Review rounds and time to merge are tracked (business-operations #37).
- **Scope discipline.** Every task is a launch blocker, launch support or post-launch. Post-launch goes in TODOS.md, not the PR.
- **The workflow is code too.** When something escapes, you change AGENTS.md so it can't happen the same way again. Example: three dependency PRs merged unreviewed (#343), so the rule now covers Dependabot too.

## Honest trade-offs

| Strength | Cost | What you'd change for a faster team |
|---|---|---|
| Very thorough: real bugs caught before customers | Slow on risky PRs; median ~20 h from open to merge | Risk tiers, round caps, smaller PRs |
| Cross-model review finds different bugs | More tokens and waiting per PR | Full cross-model review only on high-risk PRs |
| Human approval on every PR | The person reviewing becomes a bottleneck | Automated gates for low-risk PRs |
