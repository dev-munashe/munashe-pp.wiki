# Working With Founders

Working closely with directors means three things: **turn a vague request into a clear, shipped change; protect them from changes that would hurt the business; and keep them informed without making them ask.**

---

## Turning a vague request into a shipped change

1. **Restate it in one line:** "So you want field staff to see X by Friday, so they can do Y?"
2. **Ask what decision or number it serves.** The real need is often smaller, or different.
3. **Write it as an issue** with acceptance criteria. Agents work from issues, and so does the review.
4. **Ship the smallest useful version first**, then improve it.
5. **Show it**, rather than describing it.

- **You've done this:** boq-generator classifies every task as launch blocker, launch support or post-launch, and post-launch work goes into TODOS.md instead of the PR. Customer research and interviews are written up in `docs/Customer-Research.md`.
- **What it's called:** requirements clarification; scope management; MVP thinking.

## Pushing back without blocking

When a director asks for something risky by end of day:

> "I can get you a version today. The part that touches the totals I'd like to ship tomorrow behind a check, because a wrong number in front of field staff costs more than one day. Here's what you'll have today, and here's what comes tomorrow."

Offer a path, not a no: what's safe now, what needs more time, and why it matters **to them**.

## Keeping founders informed

- Short written updates: what shipped, what's next, what's blocked and who it's waiting on.
- Bad news early, with a plan.
- **You've done this:** the Nairobi issue (`aakitech/internal#73`) is a running record of dated updates, decisions and open items. The weekly pulse thread in business-operations does the same for boq-generator.

## Thinking about the business, not just the code

- **You've done this:**
  - Extension Desk: mapped how the product reaches a real farmer (structured WhatsApp capture in, sourced advice in the middle, approved advice back out), and how a district office could run it on a laptop with an open model.
  - After Nairobi: a pilot plan (one district, measures of time saved and quality), and the question of who pays (public extension, NGO, agribusiness).
  - Auto Tuckshop: pilot evidence from real shops: recording friction at busy times, trust after wrong records, the need for local onboarding.
  - boq-generator: pricing by BOQ size, a credit wallet with Stripe, WhatsApp and mobile money top-ups for the Zambian market.
- **What it's called:** product thinking; unit economics; go-to-market.
- **Line:** "I like to know which number a feature moves, for the business or for the user. It tells me how careful to be and what to build first."
