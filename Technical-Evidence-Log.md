# Technical Evidence Log

You have **142 PRs on GitHub (129 merged)**, most of them in 2026, plus delivery work in Azure DevOps going back to 2023. Lead with the numbers, then the products.

*Counts from GitHub search and the local Azure DevOps clones, 29 November 2026. Azure DevOps PR counts come from merge commits, so treat them as approximate.*

---

## The record

| Where | Product | Stack | Your work | Period |
|---|---|---|---|---|
| GitHub: aakitech/boq-generator | AI Bill of Quantities SaaS for Zambian construction | Next.js 16, TypeScript, Supabase/Postgres + RLS, Inngest, OpenAI/Gemini, Stripe, Sentry, PostHog | ~88 PRs; BOQ co-lead | Mar-Nov 2026 |
| GitHub: aakitech/agridata-ai | WhatsApp pest and disease reporting for extension officers | WhatsApp flows, structured intake | ~22 PRs | May-Nov 2026 |
| GitHub: aakitech/auto-tuck-shop | WhatsApp record book for small shops | WhatsApp, AI assistants | ~13 PRs | May-Nov 2026 |
| GitHub: aakitech/extension-desk | Agentic AI challenge entry (Nairobi finalist) | Python, MCP server, LangGraph, Ollama/qwen2.5 | MCP server, open-weights run, reviews | Oct-Nov 2026 |
| Azure DevOps: CrazyGoodCreatives | Artist booking platform | .NET, Blazor WASM, Azure AD B2C, Azure Storage, App Insights, Swagger | 98 commits, ~20 merged PRs; CI/CD to Azure App Service | Oct 2023-May 2024 |
| Azure DevOps: AakiTech Website | Company website | Sanity CMS, Vercel, Azure Pipelines | 54 commits, PRs 58-95; preview pipeline | Jul 2024-Feb 2025 |

---

## Why the GitHub profile undersells you

Say it plainly if he mentions your profile:

> "Most of my 2023 to 2025 work was in Azure DevOps on client and company projects, so it doesn't show on GitHub. There I built .NET and Blazor apps with Azure AD B2C, and I set up the CI/CD pipelines myself."

---

## Azure DevOps: what you built

### CrazyGoodCreatives (artist booking platform)

- **You've done this:** started the project with Azure AD B2C security and the database entities (PR 24); customised the B2C login UI (PR 45); profile creation with Azure Storage for images (PR 46); genre-based artist search (PR 42); Swagger API docs (PR 30); Application Insights for the deployed app (PR 52); staging environment settings.
- **The pipeline:** you set up CI (PR 28) and then CD (PR 29): `dotnet restore` → `build` → `publish` → zip artifact → publish artifact → deploy to Azure App Service, triggered on `develop`.
- **What it's called:** CI/CD; build artifacts; environment configuration; identity as a service.

### AakiTech Website

- **You've done this:** Sanity content schemas and dynamic homepage (PRs 58-63); moving hard-coded data into the CMS (PR 75); sitemap, Open Graph and SEO metadata (PRs 87, 95); view transitions (PR 81).
- **The pipeline:** you set up Azure Pipelines (PRs 76, 78) to deploy to Vercel for `main` and `develop`, run production deploys from `main`, and post the preview link as a comment on each PR.
- **What it's called:** preview environments; deploy-per-PR; secrets mapped from pipeline variables.

> Fill in before the interview: one problem you hit setting up either pipeline and how you fixed it.

---

## The strongest match to this role: boq-generator

It's numbers-heavy, used by real customers, and mistakes cost money. That's exactly what Besh described.

- **Real users:** a Zambian contractor's hand-made BOQs are the ground truth for output; a done-for-you service has been live since May 2026.
- **Numbers you protect:** quantities, rates, lump sums and totals; a rate-accuracy benchmark against human-priced BOQs.
- **Your PRs on numbers:** lump sums in every total (#370), honest labelling of guessed quantities (#224), blocking ambiguous rate schedules (#305), reporting rows that can't be written into the workbook (#275), separating outlier-rejected rates from intentional skips (#263), refusing incompatible rate specifications (#332).
- **Your PRs on data safety:** deleting duplicate rate rows safely (#300), guarding scripts against the wrong database (#302).

---

## Review-quality baseline (team-wide, 1 Aug to 7 Oct 2026)

From business-operations #37:

| Repo | Merged PRs | 2+ change-request rounds | Median open to merge |
|---|---|---|---|
| boq-generator | 73 | 6 | 19.7 h |
| auto-tuck-shop | 71 | 2 | 23.5 h |
| agridata-ai | 34 | 2 | 9.9 h |

This shows you measure your process. It also shows the gap for this role: about 20 hours from open to merge is slow for a team shipping 20 PRs a day. Say how you'd cut it (see [[Speed vs Correctness Playbook]]).
