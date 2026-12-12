# Code0 Product Management Challenge

Submission for the Product Management Intern assessment at Frigga Cloud, by **Amaan Hussain Rajnagarwala**.

The task: explore **Code0** (CodeZero), an AI-native engineering workspace for VS Code, from a developer's point of view, find real problems, and propose product improvements.

- **Product explored:** Code0 / CodeZero VS Code extension, v2.3.2
- **Repository used for exploration:** [fastapi/full-stack-fastapi-template](https://github.com/fastapi/full-stack-fastapi-template) (commit `a79cf1c`)
- **Everything in one file:** [Code0-PM-Challenge-Amaan-Hussain-Rajnagarwala.pdf](submission/Code0-PM-Challenge-Amaan-Hussain-Rajnagarwala.pdf)

## Contents

| Deliverable | File |
|---|---|
| Index and checklist | [submission/00-README.md](submission/00-README.md) |
| Product experience report | [submission/01-product-experience-report.md](submission/01-product-experience-report.md) |
| 16 product opportunities, prioritisation and roadmap | [submission/02-opportunities.md](submission/02-opportunities.md) |
| Three feature proposals | [submission/03-feature-proposals.md](submission/03-feature-proposals.md) |
| PRD with flows, wireframes, milestones and metrics | [submission/04-prd.md](submission/04-prd.md) |
| Code0 usage reflection (4 examples) | [submission/05-code0-usage-reflection.md](submission/05-code0-usage-reflection.md) |
| Screenshots, wireframes and diagrams | [submission/assets/](submission/assets/) |

## In short

- **What worked:** zero-setup repo discovery, a visible index status, and a dependency graph that was exact for the Python backend.
- **Main problems found:** the chat states wrong file paths with confidence and guesses after failed reads; the graph silently under-reports the frontend; the recommended run path was not matched to my machine (no Docker or Bun); the free-model daily quota was only announced at the end of a ten-minute run.
- **Proposals:** (1) an **Evidence Ledger** that tags each claim in an answer as verified, inferred or unverified, with a one-click re-check (full PRD); (2) an **Honest Impact Graph** that shows what it could not resolve and links frontend to backend; (3) a **Ready-to-Run Check** that tests the machine and quota before recommending a path.

## How this was made

I ran every Code0 task myself and recorded what I saw. Some of Code0's claims I checked by hand, and others I checked with an AI assistant (Claude); those are labelled "AI-assisted check" in the documents. I also used the assistant to help structure and draft the documents. Planned mode was not tested because the free-model quota ran out; the report says so.
