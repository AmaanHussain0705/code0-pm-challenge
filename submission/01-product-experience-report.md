# Code0 Product Experience Report

**Candidate:** Amaan Hussain Rajnagarwala
**Product:** Code0 / CodeZero VS Code extension (`frigga.code0`, v2.3.2)
**Date of exploration:** 12 December 2026
**Repository explored:** [fastapi/full-stack-fastapi-template](https://github.com/fastapi/full-stack-fastapi-template), commit `a79cf1c` (FastAPI backend + React frontend, about 7 MB)
**Environment:** Windows 11, VS Code 1.149, chat provider OpenRouter, model "Auto (free)"

---

## 1. Summary

Code0 promises *"understand your codebase before you change it"*, with an indexed graph of your repositories, chat that uses that index, function tracing, a Git client, and plan-then-build agents. I used four of its features on an unfamiliar repository and checked its claims against the code.

- **The structural features were the most reliable part.** The dependency graph's counts for a backend module matched the code exactly, and it surfaced a circular dependency (`app/core` and `app`) that the chat answer never mentioned.
- **The chat answers were useful but uneven.** The "how do I run and test it" answer matched the repo's own docs. The "map this project" answer got the backend mostly right but stated several wrong file paths with confidence, and it guessed where its file reads had failed.
- **Trust is the main product risk.** Answers do not show which statements were read from files and which were guessed. Silent failed reads, wrong labels (an "Express/Fastify" header on a Python project) and controls that do nothing when clicked all weaken confidence.
- **The default free path hits its limit quickly.** One tool-heavy question ended after about 10 minutes with a daily-quota message, and only at the end. That blocked the rest of my testing on that provider.
- **Biggest opportunities:** make answers show their evidence; make impact analysis (the graph) complete across frontend and backend; make setup and onboarding guidance aware of the user's machine; make cost and quota visible up front.

## 2. How I explored it

I installed the extension, cloned a public repository I had not seen before, let Code0 index it, and ran five tasks. I recorded each observation as it happened, with a screenshot, in a running log.

| # | Task | Code0 feature |
|---|---|---|
| 1 | "Give me a map of this project" | Chat |
| 2 | Inspect module dependencies and blast radius | Graph |
| 3 | Trace the API feature end to end | Functions |
| 4 | "How do I run this and run the tests?" | Chat |
| 5 | Plan a small change in Planned mode | Plans (**not completed**, see section 7) |

**Who did what (disclosure).** I ran every Code0 task and made the observations in the UI. I opened files myself to check some of Code0's claims: `api/main.py`, `routes/login.py`, `utils.py`, `routes/items.py`, `deps.py`, and the `frontend/tests/` folder. For the remaining claims I used an AI assistant (Claude) to compare Code0's output against the repository with search commands. Those items are marked **(AI-assisted check)**. Nothing in this report is a claim I did not see on screen or see confirmed in the code.

## 3. What Code0 is, as I understood it

Code0 is an AI engineering workspace inside VS Code. It indexes repositories locally into a graph (modules, symbols, imports, routes), then gives developers and coding agents that map as context. Its main parts are:

- **Chat** that answers using the index, through a model provider the user chooses (a free OpenRouter model, or a coding-agent CLI the user already has).
- **Graph**: modules and dependencies, with what depends on what.
- **Functions**: a trace of a feature or request through files.
- **Git Tree**: a visual Git client.
- **Plans / Tasks** and four modes (Normal, Auto, Planned, Coffee), where changes are planned and approved before an agent edits code.

Its core idea is **context first, then code**. The target users are developers working in unfamiliar or multi-repository codebases, and the AI coding agents they use.

## 4. What works well

1. **Zero-setup discovery.** Code0 listed the repo I opened without a manual step, and picked up a repo I cloned into a subfolder about a minute later. The Files view showed index status (`221 indexed · 11m ago`) and the chat reflected index changes straight away: after I removed a repo, the chat reported it gone.
2. **Clear promise and expectations.** The empty chat says what it can and cannot do ("it cannot touch your code until you approve a plan"). The Functions tab explains what a trace shows.
3. **Smooth sign-in.** OpenRouter sign-in completed in the browser with a clear "You're signed in" page and no key copy-paste.
4. **Graph accuracy on the backend.** For `backend/app/core`, the panel reported 15 incoming and 2 outgoing dependencies. Counting the import statements in the code gave the same numbers *(AI-assisted check)*. I confirmed one of the relationships myself by opening `api/deps.py` and seeing its `app.core` imports.
5. **Insight beyond the chat.** The graph drew a two-way dependency between `app/core` and `app` (the database module imports `crud` and `models`, which import core). A new developer should know this before editing `core`.
6. **Honest edge legend.** The trace marks solid lines as "import, read from source" and dashed lines as "inferred, hover for evidence". This is the right idea for trust.
7. **Run/test answer was accurate.** The commands for Playwright tests, the served frontend folder (`backend/app/frontend`) and the pre-commit hook all matched the repo's README and `development.md` *(AI-assisted check)*, and it used my real folder path.
8. **Transparency and control.** Every answer shows time, tokens and tool calls. There is a Stop button, queued messages while it works, and a live list of what it is reading.
9. **Tracing works without naming.** When the AI naming of features failed, I could still open a folder-level trace.

## 5. Friction and defects

Severity is my judgement of the effect on a developer trying to learn a codebase.

| # | Finding | Severity | Evidence / who checked |
|---|---|---|---|
| 1 | **Chat states wrong facts with confidence.** It said tests live in `frontend/src/tests` (component/utility tests). That folder does not exist: tests are Playwright end-to-end specs in `frontend/tests`. It also put `lint.sh` and `pre-start.sh` in the wrong folder. | High | I checked in the Explorer and opened `login.spec.ts` (first line imports `@playwright/test`). Scripts: *(AI-assisted check)* |
| 2 | **Failed file reads turn into guesses, silently.** The trace showed four reads that returned nothing ("Read the overview: no answer", "Read main.py: nothing read", "Read core: nothing read", "Read routes: no answer") and a fifth, "Read components", that is partly hidden but starts "no…". The answer then said routes were "likely React-Router pages". The project uses TanStack Router. | High | Tool trace screenshot; router *(AI-assisted check)* |
| 3 | **Graph under-reports the frontend.** `src/routes` shows 0 outgoing dependencies, yet its files import hooks, components and the API client 20+ times through the `@/` path alias. Likely cause (my inference): path aliases are not resolved. The UI gives no warning. | High | Graph panel screenshot; import counts *(AI-assisted check)* |
| 4 | **No frontend-to-backend link is drawn.** The frontend and backend appear as separate islands, so the graph cannot answer "which screens break if I change this API?". | Medium | Graph screenshots |
| 5 | **The project map misses the key wiring.** It never mentions the generated API client (`frontend/src/client`), `crud.py`, security code or database migrations. It gives a flat list of files, not how they connect. | Medium | *(AI-assisted check)* |
| 6 | **Quota is only revealed at the end.** A follow-up question ran for 9 min 57 s, used 300k tokens and 38 tool calls, and ended with: "49 of 50 free-model requests used today". There was no counter or warning earlier. The message itself was clear and offered a fix. | High | Final-message screenshot |
| 7 | **Run guide not matched to my machine.** The "recommended" option needs Docker and Bun. I have neither: both commands failed with "not recognized". The answer listed them as prerequisites but never checked. | Medium | Terminal screenshots, run by me |
| 8 | **Agent used Linux commands on Windows.** While inspecting my setup it ran `ls -la` and `which … 2>/dev/null` in PowerShell, which failed. | Medium | Tool trace screenshot |
| 9 | **Functions tab: wrong framework label.** The header said "23 FEATURES · EXPRESS/FASTIFY" for a FastAPI project. | Medium | Screenshot; cause unknown |
| 10 | **Feature naming failed** with "the reply was not in the expected format" and later "Could not name this — OpenR…" (truncated). The list remained folder paths, with no hint to retry or switch model. | Medium | Screenshots |
| 11 | **Functions trace omits `crud.py`**, where the database reads and writes happen, and labels nodes only by file name (two `__init__.py`, two `main.py`). The tab's promise ("what it reads and writes") was not visible. | Medium | Trace screenshot; `crud` gap *(AI-assisted check)* |
| 12 | **"Verify inferred edges" button did nothing** when I tried to click it, with no explanation. | Low–Medium | My attempt; cause unknown |
| 13 | **Long and costly for simple asks.** Listing repositories took 16 s and 22k tokens; the project map took 1 m 47 s and 112k tokens. | Medium | Cost line under each answer |
| 14 | **Smaller UI issues:** repo status text is cut off in a narrow sidebar and "221 indexed" has no unit; the product has several names (CodeZero AI IDE, Code0, Code Zero); a sticky "earlier entries not shown" banner covered the first prerequisite bullet; the agent added unrelated follow-up questions; a long session reached "2,163 earlier entries". | Low | Screenshots |

## 6. How accurate was Code0? (against the repo)

| Output | Verdict | Notes |
|---|---|---|
| Graph: dependency counts for `app/core` | **Correct** | 15 in / 2 out matched *(AI-assisted check)*; "10 symbols" not checked |
| Chat: `api/main.py` description | **Correct** | I verified by hand |
| Chat: `routes/login.py` description | **Mostly correct** | Left out one superuser-only route; said the file implements "helper functions" that live in `utils.py`. I verified by hand |
| Chat: where tests live and what they are | **Wrong** | Path and type, I verified by hand |
| Chat: which router the frontend uses | **Guessed, wrong** | After failed reads |
| Chat: run/test commands | **Correct** | Matched the repo's own docs *(AI-assisted check)*; not runnable on my machine |
| Functions trace of the API folder | **Mostly correct** | Arrows matched the imports I checked; `crud.py` missing |

## 7. Limits of this evaluation

- **One repository, one machine, one provider.** Results may differ with a coding-agent CLI instead of the free OpenRouter model, and with a larger or multi-repo setup, which is Code0's stronger claim.
- **Free-model effects.** Some failures (naming format error, slow answers, the quota cap) may be tied to the free model and quota rather than to Code0's design. I have flagged where the cause is unknown.
- **Task 5 (Planned mode) was not completed** because the free quota was nearly exhausted. I have therefore not judged the plan-and-build flow, the Git Tree or Session Usage.
- **Docker and Bun were not installed**, so I could not actually run or test the project. I did not test whether Code0 adapts its advice to a blocked setup: that question ended on the quota message.
- **Not tested:** multi-repo graphs, the Coffee and Auto modes, custom agents and skills, team sharing.

## 8. What this means for the product

Each theme below links to the opportunity list in `02-opportunities.md`. The priorities there will be re-scored with these findings.

| Theme | Evidence in this report | Opportunity |
|---|---|---|
| Answers that show their evidence and mark guesses | Findings 1, 2, 5 | O1 evidence-first answers |
| A complete, trustworthy impact view, including frontend and API links | Findings 3, 4, 11 | O2 pre-PR blast-radius report; O7 cross-repo contract breaks |
| Guidance that fits the user's machine | Findings 7, 8 | O6 "can I run it?" verifier; O3 onboarding path |
| Visible quota and cost, with a fallback | Findings 6, 13 | New: quota and cost transparency |
| Status that explains itself | Findings 9, 10, 12, 14 | O5 index health and freshness; small UX fixes |

## 9. Evidence

Screenshots are in `submission/assets/`. The full observation log with every entry is `assets/observation-log.md`.

| ID | Shows | File |
|---|---|---|
| E1 | Empty chat and default settings | `e01-chat-empty.png` |
| E2 | Files view with index status (`221 indexed`), chat reflecting a removed repo | `e02-files-indexed.png` |
| E3 | Project map answer, top and end (with time and token line) | `e03a-project-map-top.png`, `e03b-project-map-end.png` |
| E4 | Tool trace with "no answer" reads | *not yet captured, see note below* |
| E5 | Graph: `backend/app/core` panel (15 in / 2 out) | `e05-graph-core.png` |
| E6 | Graph: `frontend/src/routes` with 0 out | `e06-graph-routes.png` |
| E7 | Functions tab: "Express/Fastify" header, naming in progress, then the naming error | `e07a-functions-naming.png`, `e07b-functions-naming-error.png` |
| E8 | Functions trace of `backend/app/api` | `e08-functions-trace.png` |
| E9 | Run/test answer, top (prerequisites) and end | `e09a-run-test-top.png`, `e09b-run-test-end.png` |
| E10 | `docker` and `bun` not recognized in my terminal | `e10-docker-bun.png` |
| E11 | Final quota message (9 m 57 s, 300k tokens, 38 tools) | `e11-quota.png` |
| E12 | `frontend/tests` folder and `login.spec.ts` importing `@playwright/test` (my check of finding 1) | `e12-frontend-tests.png` |
| E13 | `api/deps.py` imports from `app.core` (my check of the graph) | `e13-deps-py.png` |

**E4 note:** the screenshot of the "Read routes / Read components: no answer" trace was not saved to disk. To capture it, open the Code0 chat, click **Show all**, scroll to the project-map answer, expand its tool list, and screenshot it as `assets/e04-trace-no-answer.png`.
