# PRD: Evidence Ledger for Code0 chat answers

| | |
|---|---|
| **Product** | Code0 (CodeZero) VS Code extension |
| **Author** | Amaan Hussain Rajnagarwala |
| **Status** | Draft v1 for review |
| **Date** | 12 December 2026 |
| **Related** | `01-product-experience-report.md`, `02-opportunities.md` (O1), `03-feature-proposals.md` (Proposal 1) |

---

## 1. Problem statement and objectives

### The problem
Code0's chat answers present guesses and facts in the same confident voice. While exploring an unfamiliar repository, one project-map answer contained **5 wrong or imprecise statements** (my single test, so a sample, not a rate):

1. Said tests live in `frontend/src/tests` as component tests. The folder does not exist; the tests are Playwright end-to-end specs in `frontend/tests`.
2. Said `lint.sh` and `pre-start.sh` sit in `scripts/`. They are in `backend/scripts/`, and the file is `prestart.sh`.
3. Said `main.py` serves the build "from the `frontend` directory". The code serves `backend/app/frontend`.
4. Described the routes as "likely React-Router pages" after the routes read returned nothing. The project uses TanStack Router.
5. Described `components/` generically after its read also returned nothing.

The tool trace showed at least four reads that returned nothing ("no answer" / "nothing read"). Nothing in the answer told me which parts were read and which were filled in. To trust the answer I would have to check every line by hand.

Why it matters beyond one test: 66% of developers say AI answers are "almost right, but not quite", and 45% spend more time debugging AI output than expected (Stack Overflow 2025 survey). Code0's pitch is "understand before you change", so a wrong map is worse than no map. It also feeds the agent that edits code.

### Objectives
| # | Objective | How we know |
|---|---|---|
| O1 | Developers can tell, per statement, whether it was read from the code, inferred, or not verified | Tag shown on 100% of code claims of the supported types |
| O2 | Failed reads stop turning into silent guesses | Share of unverified claims presented without a tag: 0 |
| O3 | Wrong statements reaching the developer drop | Wrong-claim rate on a fixed benchmark falls by at least half versus baseline |
| O4 | Developers can fix an unverified claim in one step | A re-check resolves a majority of unverified claims |
| O5 | Trust in the chat goes up without adding noticeable delay | Trust rating up; median added latency within budget (see NFRs) |

### Non-goals (v1)
- Verifying subjective statements ("this module is well structured").
- Verifying claims about code that is not indexed or is in a repository the user did not add.
- Changing how the agent edits code (this feature is about answers, not changes).
- Replacing the existing graph or tool trace; the ledger sits on top of them.

## 2. Personas

| Persona | Context | Need from this feature |
|---|---|---|
| **Nadia, new joiner** (developer, 2 weeks in a company) | Opens an unfamiliar service and asks Code0 to explain it; cannot yet tell right from wrong | Know what she can rely on, and where to look first |
| **Rohan, agent delegator** (mid-level developer) | Hands a change to an agent after asking Code0 for the context | Be sure the context given to the agent is real before acting on it |
| **Priya, reviewer / tech lead** | Reviews agent-assisted pull requests and onboarding notes | See which parts of an AI summary were checked, at a glance |
| **Product team (Frigga)** (secondary) | Improves answer quality | Measurable quality signal and wrong-answer reports |

## 3. User stories

| ID | Story | Priority |
|---|---|---|
| US1 | As Nadia, I want each statement about the code tagged verified, inferred or unverified, so I know what to double-check | Must |
| US2 | As Nadia, I want to click a *verified* tag and open the exact file and line, so I can confirm in seconds | Must |
| US3 | As Nadia, I want to see *why* a claim is unverified (for example "read of `routes/` returned nothing"), so I understand the gap | Must |
| US4 | As Nadia, I want a **Re-check** button that retries unverified claims and updates the answer, so I don't have to re-ask | Must |
| US5 | As Rohan, I want a summary count (verified / inferred / unverified) under each answer, so I can decide whether it is safe to hand to the agent | Must |
| US6 | As Rohan, I want a **Strict mode** that hides unverified claims, so answers I pass on contain only checked statements | Should |
| US7 | As Priya, I want corrections shown next to what the first answer said, so I can see what changed | Should |
| US8 | As any user, I want to report a wrong or incomplete claim in one click, so the product improves | Should |
| US9 | As the product team, I want anonymous counts of tags and re-check outcomes, so we can track answer quality | Could |

## 4. Requirements

### Functional requirements
| ID | Requirement |
|---|---|
| FR1 | For every chat answer, identify claims of supported types: file or folder path exists, symbol or function exists, route path and method exists, import or dependency relation, command or script location |
| FR2 | Tag each supported claim **Verified** (backed by a successful read, search or index lookup in this turn), **Inferred** (supported only indirectly, for example from file names or graph edges), or **Unverified** (relevant read failed, was never made, or contradicts the index) |
| FR3 | Show the tag inline next to the claim and a summary line (counts) under the answer |
| FR4 | A *Verified* tag opens the evidence (file and line, or index entry); an *Inferred* tag shows what it was inferred from |
| FR5 | An *Unverified* tag shows the reason in plain language, using the real tool result ("read of `routes/` returned nothing") |
| FR6 | **Re-check**: for each unverified claim, retry with a targeted read or index lookup; update the tag; if the claim is wrong, show the corrected statement and keep the original struck through |
| FR7 | **Strict mode** (off by default): omit unverified claims from new answers and say how many were omitted |
| FR8 | Claim details open in a side panel, not a modal, with actions: Re-check, Open file or folder, Report wrong or incomplete |
| FR9 | "Report wrong or incomplete" stores the claim, evidence and the user's note, with the user's consent shown once |
| FR10 | Claims outside the supported types are left untagged (never tagged "verified" by default) |
| FR11 | Works for answers produced through every provider (OpenRouter and agent CLIs); if tool results are not available from a provider, verify against the local index and file system instead |

### Non-functional requirements
| ID | Requirement |
|---|---|
| NFR1 | **Latency:** tags appear within 2 s of the answer finishing for path and symbol checks (local, no model call); the whole feature adds no more than 10% to median answer time |
| NFR2 | **Cost:** checks that can be done locally (existence of paths, symbols, routes) use no model tokens; any model-based claim extraction is capped and shown in the cost line |
| NFR3 | **Accuracy:** a *Verified* tag must never be applied without a matching successful read or index entry; false "verified" rate below 1% on the benchmark |
| NFR4 | **Privacy:** checking runs on the user's machine; source files are not uploaded (consistent with Code0's local-first design); reports include only the claim text and evidence references unless the user adds more |
| NFR5 | **Accessibility:** tags are not colour-only (text label plus shape), keyboard focusable, readable at the editor's high-contrast themes |
| NFR6 | **Consistency:** the same visual language as existing Code0 status labels and the tool trace |
| NFR7 | **Reliability:** if the checker fails, the answer still shows, with a note "evidence check unavailable" (never a silent success) |

## 5. User journey and workflows

### Journey (before and after)
**Today.** Nadia, a new joiner, maps an unfamiliar repo.
```mermaid
flowchart LR
    A["Asks for a<br/>project map"] --> B["Reads a<br/>confident answer"]
    B --> C["Cannot tell which<br/>lines were guessed"]
    C --> D["Relies on a wrong path<br/>(tests in src/tests)"]
    D --> E["Loses time<br/>debugging the mistake"]
    style D fill:#f3dcdc,stroke:#a63d3d
    style E fill:#f3dcdc,stroke:#a63d3d
```

**With the Evidence Ledger.**
```mermaid
flowchart LR
    A["Asks for a<br/>project map"] --> B["Sees tags and a summary<br/>3 verified, 2 unverified"]
    B --> C["Clicks Re-check on<br/>the unverified lines"]
    C --> D["Reads corrected,<br/>verified lines"]
    D --> E["Opens one verified<br/>file to confirm"]
    style D fill:#dcefe3,stroke:#2d7a4f
    style E fill:#dcefe3,stroke:#2d7a4f
```

### Workflow A: from answer to tags
```mermaid
flowchart TD
    A["User asks a question"] --> B["Agent reads, searches and answers"]
    B --> C["Extract supported claims from the answer"]
    C --> D{"Successful read or index entry for this claim?"}
    D -->|Yes| V["Tag Verified and link evidence"]
    D -->|Indirect only| I["Tag Inferred and show basis"]
    D -->|No, read failed or contradicts| U["Tag Unverified and show reason"]
    V --> S["Show answer with tags and summary bar"]
    I --> S
    U --> S
```

### Workflow B: Re-check
```mermaid
flowchart TD
    S["Answer shown with unverified claims"] --> R{"User clicks Re-check?"}
    R -->|No| E["Done"]
    R -->|Yes| T["Targeted read or index lookup per unverified claim"]
    T --> X{"Result"}
    X -->|Confirmed| V2["Update to Verified"]
    X -->|Corrected| C2["Show corrected claim, keep the old one struck through"]
    X -->|Still unknown| U2["Stay Unverified with updated reason"]
    V2 --> S2["Update the summary bar"]
    C2 --> S2
    U2 --> S2
    S2 --> F["Optional: Report wrong or incomplete"]
```

### Strict mode rule
When Strict mode is on, step "Show answer" omits claims tagged Unverified and adds the line "2 statements hidden because they could not be verified. Show them."

## 6. Wireframes

Source files are in `assets/wireframes/` (HTML and PNG).

**WF1: answer with evidence tags and summary bar**

![WF1 answer with evidence tags](assets/wireframes/wf1-answer-evidence.png)

**WF2: claim detail side panel for an unverified claim** (shows why it is unverified and the actions)

![WF2 claim panel](assets/wireframes/wf2-claim-panel.png)

**WF3: after Re-check** (claims corrected, old text struck through, strict mode on)

![WF3 after re-check](assets/wireframes/wf3-after-recheck.png)

Design notes:
- Tags use text plus an outline, not colour alone.
- The detail view slides in beside the answer; the user keeps the answer in view.
- The summary bar is the one place to see answer quality at a glance, next to the existing time and token line.

## 7. Milestones

| Milestone | Scope | Output | Estimate (assumes a small team already familiar with the chat and tool trace code) |
|---|---|---|---|
| **M0 Discovery** | Confirm what tool results are available to the extension per provider; define claim types; build a benchmark of 30 questions on 3 repos with known answers; measure the baseline wrong-claim rate | Benchmark and baseline report | 1-2 weeks |
| **M1 Path and symbol tags (alpha)** | Extract path and symbol claims; tag Verified / Unverified from successful and failed reads and the index; summary bar; evidence open (FR1-FR5) | Internal alpha | 3-4 weeks |
| **M2 Re-check and side panel (beta)** | Re-check with targeted reads, corrections shown, side panel, report button (FR6, FR8, FR9) | Opt-in beta for a few teams | 3 weeks |
| **M3 Inferred and relations, Strict mode** | Inferred tags, route and import claims, Strict mode, provider fallback (FR7, FR11) | Beta widened | 3 weeks |
| **M4 General availability** | Hardening, accessibility pass, telemetry dashboard, docs; on by default with a setting to turn off | GA | 2 weeks |

Estimates are planning assumptions for discussion, not commitments; M0 should replace them with data.

## 8. Success metrics and acceptance criteria

### Metrics
| Metric | Baseline | Target (proposal, to confirm after M0) | How measured |
|---|---|---|---|
| Wrong or imprecise claims per answer on the benchmark | 5 in my one project-map answer (n = 1); the real baseline comes from M0 | At least 50% lower | Benchmark of 30 questions, 3 repos, graded against the code |
| Share of claims shown with a tag | 0% | 100% of supported types | Automated check |
| False "Verified" rate | n/a | Below 1% | Benchmark audit |
| Unverified claims resolved by Re-check | n/a | 60% or more resolved or corrected | Product telemetry (counts only) |
| Users who open at least one evidence link per week | n/a | 40% of weekly chat users | Telemetry |
| Trust rating ("I can rely on Code0's answers about my code"), 1-5 | Survey in M0 | +0.5 points | In-product survey after 2 weeks |
| Median answer latency change | 0 | 10% or less added | Telemetry |
| "Wrong answer" reports per 100 answers | Unknown | Tracked; expected to rise first, then fall | Report button |

### Acceptance criteria (Given / When / Then)
1. **Verified claim.** *Given* an answer that says `api/main.py` aggregates the login router *and* the agent read that file successfully, *when* the answer is shown, *then* the claim has a **Verified** tag and clicking it opens `backend/app/api/main.py` at the relevant line.
2. **Failed read.** *Given* the agent's read of `frontend/src/routes` returned nothing, *when* the answer mentions that folder, *then* the statement is tagged **Unverified**, and the side panel says the read returned nothing.
3. **Non-existent path.** *Given* an answer states tests are in `frontend/src/tests` and that path does not exist, *when* the check runs, *then* the claim is tagged **Unverified** with the reason "path not found".
4. **Re-check corrects.** *Given* an unverified claim about where tests live, *when* the user clicks **Re-check**, *then* Code0 reads the real folder, shows the corrected statement tagged **Verified**, keeps the original struck through, and updates the summary counts.
5. **Strict mode.** *Given* Strict mode is on and an answer has two unverified claims, *when* the answer is shown, *then* those claims are hidden and a line states "2 statements hidden", with a way to show them.
6. **No false confidence.** *Given* a claim of an unsupported type, *when* the answer is shown, *then* it carries no tag (never "Verified").
7. **Checker failure.** *Given* the checker errors, *when* the answer is shown, *then* the answer appears with the note "evidence check unavailable" and no tags.
8. **Privacy.** *Given* a user reports a wrong claim, *when* the report is sent, *then* it contains only the claim, the evidence references and the user's note, and the user has agreed to this once.
9. **Accessibility.** *Given* a keyboard-only user, *when* they tab through an answer, *then* every tag can be focused and opened, and the meaning is available without colour.

## 9. Risks and open questions

| Risk or question | Mitigation or next step |
|---|---|
| Claim extraction is wrong or incomplete | Start with structured claim types (paths, symbols, routes); leave other statements untagged; measure on the benchmark |
| A "Verified" tag gives false comfort | Strict criteria (NFR3); show the evidence; audit false-verified rate before widening |
| Extra tokens and latency | Prefer local checks; cap model use; show cost in the existing cost line |
| Provider differences (agent CLIs may not expose tool results) | Fall back to checking against the local index and file system (FR11); confirm in M0 |
| Users ignore the tags | Make tags small but visible; the summary bar makes quality scannable |
| **Open:** which Code0 internals expose per-turn tool results to the extension? | Answer in M0 with the Code0 team |
| **Open:** should Strict mode default to on for agent hand-offs? | Test in beta |
| **Open:** does verification also apply to answers produced by an external agent CLI? | Decide after M0 |
