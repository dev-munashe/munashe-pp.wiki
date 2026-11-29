# Behavioural Story Bank

Have three of these ready to tell in under two minutes each: **#300 (data safety), #370 or #224 (numbers), and Nairobi (feedback and speed).** Each follows situation, action, result, lesson. Before an interview, reread the PR on GitHub so the details come from memory, not from this page.

---

## 1. Deleting duplicate rate rows without losing data (boq-generator #300, #302)

**Use for:** "Tell me about a risky change", "How do you work with AI review", "A time you got something wrong".

- **Situation:** the rate library that prices every BOQ had fully duplicated rows. Deleting from a live pricing table is the riskiest kind of change.
- **Action:** built a dedupe script with dry-run by default, a refusal without `--confirm-delete`, a verified backup on disk before any delete, and a row lock plus re-check inside each transaction. Stacked #302 on it: a guard that refuses to write to a database that isn't the expected one.
- **Result:** four review rounds, each finding a real, reproduced data-loss bug: a delimiter collision, a race, a lock Postgres doesn't actually take, values compared in two different shapes. All fixed before merge.
- **Lesson:** each fix patched the reviewer's example, not the rule behind it. So the team changed the process: risky PRs now state the invariant before coding and test against real Postgres (business-operations #37).

## 2. Getting the totals right (boq-generator #370, #224)

**Use for:** "How do you make sure numbers are right", "A bug you caught".

- **#370:** lump-sum items (Item, Sum, LS, PS units) were being left out of some totals. The fix counts them in every total. Large PR (+1,147 lines), 23 review comments, labelled `escaped-pre-review`. Own it: "My own pass missed a case; the cross-model review caught it before a customer did. Then I added that class of case to the checklist."
- **#224:** when the AI guessed a quantity, the product showed it as if it was measured. The fix labels guessed quantities honestly, so a quantity surveyor knows what to check.
- **Line:** "In a numbers product, the worst bug is a wrong number that looks right."

## 3. Two models catch different bugs (team example: auto-tuck-shop #417)

**Use for:** "Why Claude and Codex", "How do you trust AI review".

- A PR passed the author's own pass and a fresh Claude reviewer. A Codex pass then found two more blockers: a refused message counted as sent, and a race between two assistants that could wipe another sale's open question. Both were introduced by fixes to the first review's findings.
- On another PR (#414), Claude found what three fresh passes missed.
- **Line:** "It's not that one model is better; different models have different blind spots. So anything risky gets both."

## 4. Nairobi: losing the pitch, shipping the fix (Extension Desk)

**Use for:** "Tell me about a failure", "How do you take feedback", "How do you work under pressure".

- **Situation:** pitched in the first round of the African Agentic AI Challenge (Gates-funded), judged on technical architecture, 5 minutes + 2 minutes Q&A. Didn't make the top 10: the terminal demo was hard to follow, we ran over time, and two answers were weak (where WhatsApp fits, how data flows step by step).
- **Action:** the same day, an officer review page replaced the terminal (extension-desk #17, 164 tests), and the README gained a "from the field to the farmer" section.
- **Result:** people who saw it afterwards understood the product and gave strong feedback; several connections came out of it, including this role.
- **Lesson:** good engineering has to be visible quickly to the person deciding. That's also how you'd work with directors.

## 5. Setting up CI/CD from scratch (Azure DevOps)

**Use for:** "Tell me about your DevOps experience", "Why is your GitHub quiet before 2026".

- CrazyGoodCreatives: an Azure pipeline from restore to deploy on Azure App Service; Application Insights on the deployed app.
- AakiTech website: a pipeline that deploys a Vercel preview for every PR and posts the link on the PR.
- **Fill in:** one problem you hit and how you solved it.

## 6. Your own story (one or two sentences, not a section)

You grew up off-grid in rural Chipinge. The tools you build (WhatsApp reporting for extension officers, record books for small shops) serve people like the ones you grew up with. Use it to explain *why* you care about getting it right, then move straight on to the work.
