# Code0 usage reflection

**Candidate:** Amaan Hussain Rajnagarwala
**Setup:** Code0 / CodeZero v2.3.2 in VS Code 1.149 on Windows 11, chat through OpenRouter (free, "Auto" model), repository `fastapi/full-stack-fastapi-template` at commit `a79cf1c`.
**Date:** 12 December 2026

I used four Code0 features across four examples. For each one I note what I was trying to do, what Code0 did, what I checked myself, and what I did not check or could not do. Entries marked **(AI-assisted check)** were verified by an AI assistant comparing Code0's output with the repository, at my direction. I did not do those checks by hand, and I have kept them separate from my own.

---

## Example 1: Mapping an unfamiliar project (Chat)

**What I was trying to do.** Get a quick structural map of a repository I had never opened.

**What I asked.** "Give me a map of the fastapi/full-stack-fastapi-template project: main modules and what each does."

**What Code0 did.** It listed the backend and frontend modules in two tables, with other notable files and a summary. It took 1 min 47 s, 112k tokens and 17 tool calls. The trace showed at least four reads that returned nothing ("no answer" or "nothing read").

**What it helped with.** It gave me a first picture within two minutes, and the backend part was largely right: entry point, settings, routers, models, database setup.

**What I verified myself.**
- I opened `backend/app/api/main.py`: it includes the login, users, utils and items routers, and the private router only in development. Code0 matched.
- I opened `backend/app/api/routes/login.py` and listed its routes. Code0 matched on the main flow but left out the superuser-only HTML recovery route, and it said the file implements helper functions that actually live in `utils.py` (I confirmed by finding those three functions in `utils.py`).
- I looked in `frontend/` and `frontend/src`: the tests are Playwright end-to-end specs in `frontend/tests` (the first line of `login.spec.ts` imports `@playwright/test`). There is no `frontend/src/tests`, which is where Code0 said they were, and it called them component and utility tests. **Code0 was wrong here.**

**Checked by the assistant, not by me (AI-assisted check).** Script locations (`lint.sh` and `prestart.sh` are in `backend/scripts`, not `scripts/`), the folder FastAPI serves the frontend from, and that the frontend uses TanStack Router, not React-Router as Code0 guessed after a failed read. It also left out the generated API client that connects the frontend and backend.

**What I learned.** The answer read as one confident voice, so I could not tell the correct lines from the guessed ones. I only found the errors because I went and checked. This became the basis of my main proposal (the Evidence Ledger).

---

## Example 2: Judging the impact of a change (Graph)

**What I was trying to do.** See what depends on a core backend module before changing it.

**What I did.** Opened the Graph tab, selected `backend/app/core`, then selected two frontend modules.

**What Code0 did.** For `core` it showed 15 incoming and 2 outgoing dependencies, and which modules they come from. It highlighted the neighbours and dimmed the rest. For the frontend it showed `src/routes` with 0 outgoing dependencies and said "imports nothing shown here".

**What it helped with.** The graph made the structure of the backend much clearer than the chat answer. It also showed a two-way relationship between `app/core` and `app` that the chat never mentioned.

**What I verified myself.** I opened `backend/app/api/deps.py` and saw the imports from `app.core` (security, config, db), which confirms that `api` depends on `core`.

**Checked by the assistant (AI-assisted check).** The counts matched the code exactly: 15 imports of `app.core` from outside it and 2 imports from `core` back into `app`. Also, the claim of 0 outgoing dependencies for `src/routes` looks wrong: those route files import hooks, components and the API client through the `@/` alias more than 20 times. The likely reason is that the graph does not resolve that alias (this is an inference).

**What I could not check.** I could not click "Verify inferred edges" (nothing happened and nothing told me why), and I did not check the "10 symbols" figure.

**What I learned.** The graph was the most reliable part of Code0 for the backend, and silently incomplete for the frontend. Nothing in the screen told me which one I was looking at.

---

## Example 3: Tracing a feature (Functions)

**What I was trying to do.** Follow the API feature from where requests arrive through to the data layer.

**What happened.** The tab listed 23 "features" under a header that said "EXPRESS/FASTIFY", although this project is FastAPI. The features were folder paths, and the AI step that names them failed with "the reply was not in the expected format". I opened the `backend/app/api` trace anyway.

**What Code0 did.** It drew entry files (`login.py`, `items.py`, `users.py`, `utils.py`, `private.py`), the files they pass through, and the files at the end (`db.py`, `models.py`, `config.py`), with solid lines for imports read from source and dashed lines for inferred ones.

**What I verified myself.** I opened `backend/app/api/routes/items.py` and saw it imports from `deps.py` and `models.py`, which matches its arrows. I did not hover over a dashed edge, so I cannot say what the "evidence" looks like.

**Checked by the assistant (AI-assisted check).** The arrows matched the real imports I did not check by hand, except that `crud.py`, which does the database reads and writes, is missing. Files were labelled by name only, so two `main.py` and two `__init__.py` could not be told apart.

**What I learned.** The trace works even when the naming step fails, which is good. But it did not show what a request reads and writes, which the tab says it will.

---

## Example 4: Running the project and its tests (Chat)

**What I was trying to do.** Find out how to run the project and its tests.

**What I asked.** "How do I run this project locally and run the tests?"

**What Code0 did.** In 13 s (37k tokens, 4 tools) it gave a prerequisites list (uv, Bun, and Docker for the database and mail catcher), two terminal blocks with my real folder path, URLs, and frontend end-to-end test commands. It offered to start the stack for me.

**What I verified myself.** I ran `docker compose up -d db mailpit` and `bun --version` in my terminal. Both failed with "not recognized": **I do not have Docker or Bun installed**, so the path Code0 marked "recommended" could not run on my machine. Code0 had listed the tools but had not checked whether I had them.

**Checked by the assistant (AI-assisted check).** The visible commands matched the repository's own README and `development.md`: `bunx playwright test`, `docker compose up -d --wait backend`, `uv run prek install -f`, and the `backend/app/frontend` output folder.

**What went wrong.** I then asked: "I don't have Docker or Bun installed. What is the minimum I can do to run the backend tests on Windows?" Code0 worked for 9 min 57 s, used 300k tokens and 38 tool calls, ran Linux commands (`ls -la`, `which ... 2>/dev/null`) in my PowerShell that failed, and ended with no answer, only: "49 of 50 free-model requests used today on this OpenRouter account." I had been waiting about 12 minutes by then and was considering stopping it. I therefore cannot say whether it would have adapted its advice. This is the limit of my test, not a verdict on Code0's reasoning.

**What I learned.** The answer was accurate to the docs but not matched to my machine, and the cost of the free tier only showed up at the end. These two points became my third proposal (a pre-flight "ready to run?" check).

---

## What I did independently of Code0

While reading the backend files, VS Code showed warning badges (4 on two tabs, 8 in Problems). I guessed they came from Python packages not being installed in a fresh clone. I ran `uv sync` in `backend/`, selected the new environment, and the badges disappeared. This was my own test, not Code0's, and I did not blame Code0 for it.

## How I used AI assistance
I used an AI assistant (Claude) in three ways: to compare Code0's claims against the repository with search commands (marked above), to help structure and draft the documents from my observation log, and to suggest checks to run. Every observation about what appeared in Code0's interface comes from my own screens and screenshots. The log of observations is in `assets/observation-log.md`.

## What I did not do
- **Planned mode, plans and tasks, the Git Tree and Session Usage** were not tested: the free-model request limit was nearly used up after the earlier examples.
- I used one repository and one provider. Results with an agent CLI or a multi-repository setup may differ, and multi-repository context is Code0's strongest claim.
- I did not test installing Docker or Bun to complete the run.

## Overall
Code0's strongest parts were the structural ones: it found my repository without setup, kept a visible index status, and the graph was exact for the backend. Its weakest parts were about trust: confident wrong details in the chat, silent failed reads, an incomplete frontend graph with no warning, and a quota limit announced only after ten minutes. The proposals I wrote target those gaps.
