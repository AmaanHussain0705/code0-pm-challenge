# Product improvement opportunities for Code0

**Version 1.** Built from three sources: (a) Code0's published README (v2.3.2), (b) public research on developer pain points, and (c) my hands-on exploration of the product on `fastapi/full-stack-fastapi-template` (see `01-product-experience-report.md`). Each opportunity says what real problem it solves and how strongly my own testing supports it.

## 1. The problems behind the ideas (research)

| # | Finding | Source |
|---|---|---|
| R1 | AI output that is "almost right, but not quite" is the top frustration (66%); 45% spend more time debugging AI code than expected; trust in accuracy is falling. | [Stack Overflow 2025 Developer Survey](https://stackoverflow.blog/2025/07/29/developers-remain-willing-but-reluctant-to-use-ai-the-2025-developer-survey-results-are-here/), [The Register](https://www.theregister.com/2025/07/29/coders_are_using_ai_tools/) |
| R2 | Time to productivity in an unfamiliar legacy codebase varies hugely (2-4 weeks to 5+ months in one case study); missing documentation and knowledge held by few people are the main blockers. | [arXiv 2603.25391](https://arxiv.org/pdf/2603.25391) |
| R3 | Newcomers need a staged path (what to read first, who to ask, how to run it); cognitive overload is the core problem. | [Microsoft onboarding study](https://ar5iv.labs.arxiv.org/html/2103.05055), [Towards the First Code Contribution](https://arxiv.org/html/2404.18677v1) |
| R4 | Agents working across repo boundaries make changes that compile locally but break contracts elsewhere; blast radius is a dependency-graph question that API specs alone do not answer. | [DEV Community](https://dev.to/danielwe/ai-coding-agents-need-cross-repo-context-the-teams-running-them-at-scale-are-already-building-it-ek0), [The Hacker News](https://thehackernews.com/expert-insights/2026/08/the-missing-context-layer-for-ai-agents.html) |
| R5 | Software visualisation helps onboarding when tied to concrete tasks. | [arXiv 2401.09605](https://arxiv.org/pdf/2401.09605) |

Several R4 sources are vendor or practitioner write-ups, not controlled studies. A widely quoted "72% need over a month to submit three PRs" figure traces back to a vendor blog and is deliberately not used.

## 2. Long list (16 opportunities)

"Seen" is how directly my own testing supports the problem: **2** = I hit it, **1** = partly or indirectly, **0** = from README or research only.

| ID | Opportunity | Real problem it solves | Seen |
|---|---|---|---|
| O1 | **Evidence ledger for chat answers:** tag each statement as verified (with file and line), inferred, or unverified (the read failed); one-click open and re-check | Confident wrong paths and guesses after failed reads cost debugging time and erode trust (R1). In my test the project map had 5 wrong or imprecise statements in one answer and gave no way to tell them from correct ones | 2 |
| O2 | **Change-impact report across the whole stack:** from a diff, plan or selected module, list affected modules, endpoints, tables and the frontend screens that call them | Developers and agents change code without knowing what depends on it (R4). The graph covered the Python backend well but drew no frontend-to-backend link | 2 |
| O3 | **Onboarding path:** auto-generated "first week" tour (entry points, key modules, how to run, where tests live) built from the graph | Newcomers don't know what to read first (R2, R3). The project map was a flat file list and missed the generated API client that links frontend and backend | 1 |
| O4 | **Branch-aware index:** index and answer for the branch you are on | README says indexing covers the default branch; people work on feature branches, so answers can disagree with the code in front of them | 0 |
| O5 | **Index health and freshness panel:** last-indexed commit, parser coverage, what was skipped, what "221 indexed" counts | Users cannot tell whether graph and answers are fresh or partial. Status text was truncated and its unit was unclear | 1 |
| O6 | **Machine-aware run check ("ready to run?"):** detect OS, shell and missing tools (Docker, Bun, uv) before recommending a path; offer the closest alternative | The "recommended" run path needed Docker and Bun; I had neither. The agent also used Linux commands in PowerShell | 2 |
| O7 | **Cross-repo contract-break detection:** flag consumers of an endpoint, event or table when it changes | Agent and human changes break other services (R4). Not testable on one repo | 0 |
| O8 | **Expertise map:** who last changed and most knows each module | Knowledge is held by few people (R2); Git data is already there | 0 |
| O9 | **Shareable exploration trails:** export a chat and graph path as a markdown tour | Each newcomer rebuilds understanding from scratch (R2) | 0 |
| O10 | **Test-gap overlay on the graph** | Changes ship without tests. Chat also mis-described where tests live | 1 |
| O11 | **Plan preview from the graph:** likely files and risk before approving a plan | Approving a plan blind is risky. Not tested (quota) | 0 |
| O12 | **Doc-drift detector:** flag docs that contradict the code graph | Outdated docs are the main newcomer blocker (R2) | 0 |
| O13 | **Answer feedback loop:** "wrong / incomplete" on an answer, logged for the team | The product team cannot see where answers fail | 0 |
| O14 | **Editor-native context:** CodeLens showing callers, callees and owning module | Switching to a separate graph view breaks flow (R5) | 0 |
| O15 | **Quota and cost transparency:** show remaining free requests and expected cost before a long run; warn and offer a fallback provider | One tool-heavy question ran 9 min 57 s, used 300k tokens and 38 tool calls, then ended on "49 of 50 free requests used today". Nothing warned me earlier | 2 |
| O16 | **Graph coverage indicator:** show what the graph could not resolve (unresolved aliases, unsupported languages, inferred edges) | The frontend `routes` module showed 0 outgoing dependencies although its files import hooks, components and the API client through the `@/` alias. The UI gave no hint it was incomplete | 2 |

## 3. Prioritisation

**Method.** Impact (1-5: how many developers, how often, how costly the problem) times Feasibility (1-5: effort and dependencies, judged from the README's described architecture). Ties are broken by how directly I saw the problem ("Seen"). Scores are my judgement, not measured.

| ID | Impact | Feasibility | Score | Seen | Reasoning |
|---|---|---|---|---|---|
| O1 | 5 | 4 | **20** | 2 | The tool already records every read; marking results as verified, inferred or unverified reuses that data |
| O15 | 4 | 5 | **20** | 2 | A counter and a pre-run warning; high first-run impact on the free path |
| O16 | 4 | 5 | **20** | 2 | Count unresolved imports per module and show it; protects trust in the graph |
| O6 | 4 | 4 | **16** | 2 | OS and tool detection is simple; choosing an alternative path is the harder part |
| O2 | 5 | 3 | **15** | 2 | Needs alias resolution and frontend-to-API edges; biggest payoff |
| O5 | 3 | 5 | **15** | 1 | Surface data that exists; fix truncation |
| O13 | 3 | 5 | **15** | 0 | Cheap, but benefits the product team more than users |
| O3 | 4 | 3 | 12 | 1 | Depends on O1 and O2 for a trustworthy tour |
| O4 | 4 | 3 | 12 | 0 | Per-branch index storage |
| O8, O9, O14 | 3 | 4 / 4 / 3 | 12 / 12 / 9 | 0 | Useful, not urgent |
| O10, O11 | 3 | 3 | 9 | 0-1 | Depend on other work |
| O7 | 5 | 2 | 10 | 0 | Valuable, needs reliable cross-repo edges |
| O12 | 3 | 2 | 6 | 0 | Noisy |

**Selected for proposals (the three strongest):**

1. **O1 Evidence ledger.** Highest impact, high feasibility, and I hit it directly. It addresses the trust problem that decides whether anyone relies on the chat. *Chosen for the full PRD.*
2. **O2 + O16 "Honest impact graph".** Impact analysis is Code0's differentiator, but today it is complete for Python and silently incomplete for the frontend. Showing coverage (O16, cheap) and then closing the gaps (O2) turns a good demo into something a developer can rely on.
3. **O6 + O15 "Ready-to-run check".** Both are first-run problems: the developer finds out *after* spending minutes that the machine or the quota cannot support the recommended path. A pre-flight check serves both.

**Why not the others first?** O3 (onboarding path) depends on trustworthy answers and a complete graph, so it follows O1 and O2. O7 (cross-repo contracts) is the most valuable long-term but needs reliable edges first, and I could not test it on a single repository.

## 4. Roadmap view

| Horizon | Items | Rationale |
|---|---|---|
| **Now (weeks)** | O15 quota meter, O16 coverage indicator, O5 status text, O1 first version (verified / unverified tags) | Mostly surfacing data Code0 already has; directly removes the trust and first-run friction I hit |
| **Next (a quarter)** | O1 full ledger and re-check, O6 ready-to-run check, O2 alias resolution and frontend-to-API edges | Needs new analysis; builds on "Now" |
| **Later** | O3 onboarding path, O4 branch-aware index, O7 cross-repo contracts, O13 feedback loop | Depend on trusted answers and a complete graph |

## 5. Evidence caveat
My testing used one repository, one machine and the free OpenRouter model. Some failures (naming format error, slow answers, the quota cap) may depend on that provider. Where the cause was unknown, the report says so.
