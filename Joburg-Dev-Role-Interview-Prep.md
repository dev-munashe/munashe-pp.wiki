# Joburg Developer Role: Interview Prep

The interview is about one thing: **can you ship 10 to 20 PRs a day for directors and field staff without getting the numbers wrong.** You already have the record to show that. This page is the starting point; the rest of the wiki holds the detail.

*Prepared 29 November 2026. Interview expected Tuesday 1 December 2026; not yet booked (see [Open Items](Joburg-Dev-Role-Open-Items)).*

---

## How this came about

- Met Besh at the African Agentic AI Challenge in Nairobi (15-20 Nov 2026). Between sessions he talked about how he works: Claude for review, self-reviewed PRs with no human reviewer, because the team values shipping fast.
- After the event he scrolled through your GitHub on your laptop. In hindsight he was vetting you.
- You followed up. On 22 Nov he sent a voice note about the role and asked for a date. You offered Friday or Tuesday; he said Tuesday may work.
- He mentioned a **3-month probation**, starting at around **R30,000 a month**, to be discussed later.

## The role, in Besh's words (voice note, 22 Nov 2026)

> "The workload is heavy... you'll be working with different people and it's just a lot of work."
>
> "To prepare for the interview, you need to be very charismatic. You need to show that you're an experienced person, you've worked with Claude, and you basically can do the job. Trust yourself."
>
> "It's very fast pace. You'd be shipping 30 to 50 — okay, I'm pushing it, that's what I do. You'd be expected to ship 10 to 15 to 20 pull requests a day."
>
> "The work is also high value. It's used by the staff in field or the director, so there can be no mistakes. Mistakes have major consequences. There's a lot of numbers."

Local transcript; a few words may be slightly off.

## What he's really testing

| Test | What a strong answer shows | Where to prepare |
|---|---|---|
| Speed | You already ship many PRs with agents, and you know how to go faster safely | [[Speed vs Correctness Playbook]] |
| Correctness with numbers | Totals, rates and calculations are protected by tests and checks, not hope | [[Speed vs Correctness Playbook]], [[Behavioural Story Bank]] |
| Agents as a system | You design the workflow (AGENTS.md, cross-model review, risk tiers), not just prompt | [[How I Work Agentic Workflow]] |
| Experience | A real record with numbers, beyond what GitHub shows | [[Technical Evidence Log]] |
| Founders and directors | You turn a vague request into a shipped change, and push back when needed | [[Working With Founders]] |
| Confidence ("charismatic") | Short, specific answers with numbers and real examples, said out loud | [[Joburg Dev Role Interview QA]] |

## Your one-minute pitch

> "I'm a software developer from Zimbabwe, based in South Africa. This year I've shipped over 140 pull requests on GitHub, most of them agent-assisted, on products with real users: an AI bill-of-quantities tool for Zambian contractors, where every number matters, and WhatsApp tools for extension officers and small shops. Before that I spent two years in Azure DevOps building .NET apps and setting up CI/CD pipelines. The way I work is simple: agents write the code, a different model tries to break it, and the riskier the change, the harder it gets checked. That's how I move fast without shipping wrong numbers."

Practise it until it takes under a minute without notes.

## Show, don't just tell

Offer to **show your workflow live** on a small real issue: the agent reading the issue, writing the code, running tests, and Codex reviewing it. Record a 2-minute screen capture as a fallback in case there's no time or the connection fails.

## Preparation plan

| When | What |
|---|---|
| Sun 29 Nov | Message Besh to confirm Tuesday. Read this wiki through once. |
| Mon 30 Nov | Practise the pitch and three stories out loud. Record the demo. Fill in the [Open Items](Joburg-Dev-Role-Open-Items). |
| Mon 30 Nov evening | Mock interview with Brighton using the [Q&A](Joburg-Dev-Role-Interview-QA). |
| Tue 1 Dec | Reread the pitch and the questions to ask. Interview. |
| After | Write a dated debrief page here, the same day. |
