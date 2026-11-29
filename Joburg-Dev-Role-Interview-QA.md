# Joburg Dev Role: Interview Q&A

Each answer is written to be **said**, in about 30 to 60 seconds. Read it, then put it away and say it in your own words. Brighton or an agent can play Besh and ask these in random order.

---

## About you

**1. Tell me about yourself.**
Use the one-minute pitch on [[Joburg Dev Role Interview Prep]]: Zimbabwean developer in South Africa, 140+ PRs this year, mostly agent-assisted, on products with real users, a numbers-heavy BOQ tool, Azure DevOps before that, and "agents write, a different model tries to break it".

**2. Your GitHub looks quiet before 2026. Why?**
"Most of my 2023 to 2025 work was in Azure DevOps on client and company projects: .NET and Blazor apps with Azure AD B2C, and I set up the CI/CD pipelines myself. This year the work moved to GitHub, which is where you see the 140-plus PRs."

**3. Why this role?**
> Fill in, in your own words. Suggested direction: you want a fast, high-ownership team where shipping is the job, you already work this way with agents, and you want to do it at a bigger scale alongside people who move faster than you.

## How you work

**4. Walk me through how you go from an issue to a merged PR.**
"The agent ranks the milestone's issues by urgency and dependencies. For each one, AGENTS.md makes it read the issue, check open PRs and the docs for that area. It builds and runs the full test suite. Then it does an adversarial pass on its own work: what would still pass if the feature were deleted? Then a different model, Codex, reviews it fresh with only the PR and the issue. Blockers go back to the coding agent until it's clean, and I post one comment summarising what each review found and fixed."

**5. How many PRs do you ship? Could you do 10 to 20 a day?**
"This year I've shipped over 140 on GitHub alongside other work. To get to 10 to 20 a day, I'd make PRs smaller, run several agents in parallel in separate worktrees, and match review depth to risk: a copy change doesn't need the loop a totals change does. My process is thorough, and I know where it's slower than it needs to be."

**6. We don't do human review. Are you comfortable with that?**
"Yes, as long as the safety moves somewhere else. I'd want fast CI on every PR, preview deploys, error tracking, a quick rollback and feature flags for risky changes. And for anything touching money or totals, I'd still use two different models, because they catch different bugs."

**7. How do you know the agent's code is correct?**
"Three layers. Tests are the source of truth, and I never let an agent weaken a test to get to green. Then the agent attacks its own work: which states do the tests never construct? Then a different model reviews it without seeing my reasoning. And I make sure I can explain why a fix works, not just that it passes."

**8. When don't you trust the agent?**
"Concurrency, partial failures, and data integrity. Models handle those poorly unless they deliberately build the interleaving. We saw it on a PR that deleted duplicate pricing rows: four rounds, each one a real data-loss bug. That's why risky PRs now state the invariant before any code and test against real Postgres." (Story 1 in the [[Behavioural Story Bank]].)

**9. How do you keep an agent's context right across sessions?**
"AGENTS.md. It sets session-start checks, the invariants for each area, the stack and commands, and the review steps. It re-runs on every task switch, so context from one issue doesn't leak into another. And docs change in the same PR as the code, so the next session doesn't plan against a system that no longer exists."

## Numbers and mistakes

**10. This product has a lot of numbers and no room for mistakes. How do you work with that?**
"That's what I do on the BOQ generator: quantities, rates and totals for real contractors. I use golden tests with hand-checked outputs, check that totals reconcile with their parts, and test edge cases on purpose: rounding, nulls, duplicates, `<` versus `<=`. When input is ambiguous, the product refuses instead of guessing. The worst bug in a numbers product is a wrong number that looks right."

**11. Tell me about a mistake you made.**
Story 2 (#370) or story 1 (#300). Say what was missed, how it was caught, and **what you changed so that class of bug can't slip through again.**

## Founders and pace

**12. A director wants something by end of day and it's risky. What do you do?**
"I give them a path, not a no: what I can ship safely today, what needs one more day behind a check, and why. Then I deliver what I said I would." (See [[Working With Founders]].)

**13. How do you work with non-technical people?**
"I restate the request in one line, ask what number or decision it serves, write it as an issue with acceptance criteria, ship the smallest useful version and show it. Nairobi taught me that the work has to be visible fast to the person deciding."

**14. What would you automate first if you joined?**
"I'd learn how you work first. Then likely: an AGENTS.md for the codebase if there isn't one, tests around the most important numbers, and automated review in CI with depth based on risk. Those let everyone ship faster without more mistakes."

## Practical

**15. Salary expectations?**
"You mentioned around R30,000 to start during probation. I'm comfortable starting there, and I'd like to agree now on when we review it and what success at three months looks like."

> Check this against the [Open Items](Joburg-Dev-Role-Open-Items) first, especially relocation costs.

**16. Can you start soon, and work in person in Joburg?**
> Fill in after deciding: start date, relocation plan from Cape Town, and anything that needs settling first.

---

## Delivery tips

- Start with the answer, then one example with a number.
- Stop after 60 seconds; let him ask the follow-up.
- If you don't know: "I haven't done that yet. Here's how I'd approach it."
- Use the names from [[How I Work Agentic Workflow]] (cross-model review, invariants, risk tiers). They show you know the field.
