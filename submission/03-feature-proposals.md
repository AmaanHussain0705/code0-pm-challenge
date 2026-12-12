# Three feature proposals for Code0

Each proposal comes from a problem I hit while exploring Code0 on an unfamiliar repository (details and evidence in `01-product-experience-report.md`; ranking in `02-opportunities.md`). Technical notes are based on what the README describes (a local index of symbols, imports and routes; agent tools for search, symbol lookup, references, file reads and dependency graph; a tool trace shown in chat). I have not seen Code0's source, so feasibility notes are assumptions to be checked with the team.

---

## Proposal 1: Evidence Ledger (strongest, full PRD in `04-prd.md`)

### Problem statement
Code0's chat answers read as equally confident whether a statement was read from a file or guessed. In my test of the project-map answer:
- It said tests live in `frontend/src/tests` (component and utility tests). That folder does not exist; the tests are Playwright end-to-end specs in `frontend/tests`.
- Two directory reads in the tool trace were marked "no answer"; the answer then said the routes were "likely React-Router pages". The project uses TanStack Router.
- It named scripts in the wrong folder, and left out the generated API client that connects the frontend to the backend.

The user has no way to see which of the statements are reliable, so they must check everything by hand, which cancels the time saved. Industry data points the same way: 66% of developers say AI answers are "almost right, but not quite" and 45% spend more time debugging AI output than expected (Stack Overflow 2025 survey).

### Target users
- Developers new to a codebase (the most likely to believe a wrong path).
- Developers who delegate changes to an agent and need to trust the context it was given.
- Team leads who review agent-assisted work.

### Proposed solution
Every statement in a chat answer that makes a claim about the code gets one of three tags, computed from the tool calls the agent actually made:
- **Verified**: the claim is backed by a file or symbol the agent read, shown with file and line; one click opens it.
- **Inferred**: supported only indirectly (for example from file names or the graph); shows what it was inferred from.
- **Unverified**: the relevant read failed or never happened. Shown in a distinct style with the reason ("could not read `routes/`").

A summary line under the answer ("8 verified, 2 inferred, 1 unverified") and a **Re-check** action that retries the unverified claims. An optional **Strict mode** hides unverified claims.

### User workflow
1. The developer asks, "Give me a map of this project."
2. The answer appears with small tags on each module line and a summary line.
3. They see one line tagged *Unverified* ("tests in `frontend/src/tests`, could not read directory"), click **Re-check**, and Code0 reads the folder and replaces the line with the correct, now verified one, or removes it.
4. They click a *Verified* tag to jump to the file and confirm in seconds.
5. They can report a wrong answer from the same panel (feeds the product team's quality data).

### Expected benefits
- Fewer wrong beliefs reaching the developer, and less time spent double-checking.
- Failed reads stop turning into silent guesses.
- Gives the product team a measurable quality metric (share of verified claims; wrong-claim reports).
- Builds trust, which decides whether developers use the chat for real work.

### Technical considerations and dependencies
- **Data already exists:** the chat shows each tool call (reads, searches, "no answer" results). Evidence for a claim can be linked to those results.
- **Claim extraction:** a second pass (LLM or rule-based) splits the answer into claims and matches each to tool results. This is the risky part; start with structured claim types that are easy to check (file paths, symbol names, route paths, import relations) and leave subjective statements untagged.
- **Cost:** adds tokens and latency; run the checker cheaply (path and symbol existence checks need no model) and cap it.
- **Provider independence:** works the same for OpenRouter and agent CLIs only if tool results are available from the provider; for CLI-driven agents, fall back to checking paths and symbols against the local index.
- **Dependencies:** none outside Code0; improves further once the graph coverage work (Proposal 2) exists.

---

## Proposal 2: Honest Impact Graph

### Problem statement
Impact analysis is Code0's main promise ("judge the blast radius of a change before you touch the implementation"). For the Python backend it was exact in my test: the panel for `backend/app/core` said 15 incoming and 2 outgoing dependencies, and counting the import statements gave the same numbers. It also revealed a two-way dependency between `app/core` and `app` that the chat missed.

For the frontend it was silently incomplete:
- `src/routes` showed **0 outgoing dependencies**, although its files import hooks, components, the API client and utils through the `@/` path alias more than 20 times.
- The frontend and backend appeared as two disconnected islands, although the frontend calls the backend through a generated API client. So the graph cannot answer "which screens break if I change this endpoint?"
- Nothing in the UI warned that the view was incomplete, and the "Verify inferred edges" control did nothing when I tried to click it.

A developer who trusts this graph will under-estimate the impact of a change, which is the failure the graph exists to prevent.

### Target users
- Developers making a change in an unfamiliar module.
- AI coding agents that use the graph as context (wrong edges become wrong changes).
- Reviewers judging the risk of a pull request.

### Proposed solution
1. **Coverage indicator (small, first):** every module panel shows how complete its picture is: "9 of 31 imports resolved; 22 unresolved (path alias `@/`)", with a link to the list.
2. **Resolve the gaps:** read `tsconfig` / bundler aliases to resolve TypeScript imports.
3. **Link the stacks:** connect a frontend API call to the backend route it hits, using the generated client or the OpenAPI spec (shown as a clearly marked "inferred" edge).
4. **Change-impact report:** select a module, a function or a diff, and get a ranked list of affected modules, endpoints, tests and frontend screens, each with its confidence (read from source vs inferred).
5. Make "Verify inferred edges" work and explain itself (what it checks, result, why disabled).

### User workflow
1. Before editing `POST /login/access-token`, the developer selects it in the graph (or runs "Impact of my diff").
2. The report lists the backend modules that use it, the generated client function that calls it, the frontend screens (`login`, `reset-password`) that use that function, and the Playwright specs that cover it.
3. Edges are labelled *source* or *inferred*; a banner says "2 modules partly unresolved".
4. The developer decides what to test and review, or hands the list to the agent as scoped context.

### Expected benefits
- Fewer surprises in review and production, because the cross-stack effect is visible.
- The graph becomes something to rely on, not only to look at.
- Agents work from a more complete context, which directly improves the changes they make.

### Technical considerations and dependencies
- **Alias resolution:** read `tsconfig.json` `paths` and bundler config (assumes parsers already extract imports; this adds a resolver step). Moderate effort; per-language.
- **Frontend-to-API edges:** match generated client operations to backend routes by operation id or path and method. Works best when an OpenAPI spec exists; otherwise inferred by URL patterns with lower confidence.
- **Diff input:** needs the working tree diff; the README says uncommitted work is read from the working tree, so the input already exists.
- **Dependencies:** the coverage indicator has none and can ship first. The impact report builds on the resolver and the edge linking.
- **Risk:** false edges. Mitigate with the source / inferred labels and the verify step.

---

## Proposal 3: Ready-to-Run Check

### Problem statement
When I asked how to run the project, Code0's answer was accurate against the repo's own docs. But its "recommended" path needed Docker and Bun, and I had neither: both commands failed with "not recognized". The answer listed prerequisites but never checked them against my machine, and when I asked for the minimum to run the backend tests without Docker, the agent started probing my setup with Linux commands (`ls -la`, `which ... 2>/dev/null`) in a Windows PowerShell, which failed, and the turn ended about ten minutes later on the free-tier cap ("49 of 50 free-model requests used today") with no answer.

Two "will this work for me?" questions are only answered *after* the user has spent time:
- Can my machine run the recommended setup (OS, shell, installed tools)?
- Can my provider afford this turn (remaining quota, expected cost)?

New developers fail here before they ever see the product's value, and setup friction is a known first wall for newcomers (onboarding research).

### Target users
- New users in their first session, and developers new to a repository.
- Windows users and people without Docker or common runtimes.
- Anyone on a free model with a daily quota.

### Proposed solution
A short **pre-flight check** that runs before Code0 recommends commands or starts a long agent turn:
- **Machine:** detect OS, shell, and presence and versions of the tools the repo needs (derived from README, `package.json`, `pyproject.toml`, compose files). Show a checklist: Docker missing, Bun missing, uv found.
- **Path choice:** if the recommended path is blocked, propose the closest runnable alternative (for example tests that do not need Docker, or install links) and use commands for the user's shell.
- **Quota and cost:** a visible meter ("14 of 50 free requests left today") and a warning before turns likely to be expensive ("this may use 20+ requests"), with a fallback provider choice.
- **Fail fast:** if the quota will not cover the task, say so up front instead of after ten minutes.

### User workflow
1. The developer opens a repository and asks how to run it.
2. Code0 first shows "Readiness: 3 of 5 tools found; missing Docker, Bun; shell: PowerShell; free requests left today: 12".
3. It offers: *Install the missing tools*, *Use a path without Docker (backend tests only)*, or *Switch provider*.
4. It then answers in PowerShell syntax, and every command shown is checked to be runnable in that environment.

### Expected benefits
- The first successful run happens faster, and failed first sessions drop.
- Removes the costliest surprise I hit (a ten-minute turn with no answer).
- Makes the free tier feel predictable, which supports conversion to paid use of a provider or plan.

### Technical considerations and dependencies
- **Local detection** is cheap (`where` / `which`, version commands) and runs in the extension. Requirement extraction from repo files is heuristic; start with well-known files and show what it detected.
- **Safety:** detection must only run read-only commands, with the user's consent shown once.
- **Quota data:** Code0 already shows the exact count when the cap is hit ("49 of 50 free-model requests used today"), so the number is known to it at that point. Whether it can be read earlier (for example from the provider's response headers or an account call) is an assumption to check with the team. For CLI-driven agents the meter may not apply.
- **Cost estimate:** use past tool-call counts per question type as a rough guide; label as an estimate.
- **Dependencies:** none; the shell-aware command generation is also a small fix for the Linux-on-Windows problem.
