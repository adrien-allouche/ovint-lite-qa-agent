# OVINT-Lite QA Agent

> 🚧 **Work in progress.** MVP target: 25 Dec 2026.

An **autonomous LLM testing agent** that explores and tests a small mock *online video intelligence* app,
with deterministic checks and evaluation of the app's own AI output.

## What it is

| Part | What | Status |
|---|---|---|
| **A. App under test** | FastAPI backend + minimal dashboard. Mock "video" records (transcript, on-screen text, location, account) → rules-based alerts + an LLM assessment per record (category, severity, summary, entities). Contains intentionally planted bugs. | Planned (MVP) |
| **C. Autonomous QA agent** | My own agent loop using LLM tool calling + Playwright: navigates real user workflows, observes, and reports bugs as structured JSON. Step limits, traces, and automatic scoring against the planted bugs (found / missed / false positives). | Planned (MVP) |
| **D. AI output evaluation** | Consistency of the app's LLM assessments over repeated runs. | Planned (MVP) |

## Roadmap (post-MVP)

- **B. Deterministic test framework:** Pytest + Playwright API/integration/E2E layers, pytest-bdd scenarios, Docker Compose, GitHub Actions.
- **D. Full evaluation:** precision/recall against hand-labelled data, faithfulness checks, calibrated LLM-as-judge.
- **E. Ownership:** nightly agent + eval runs in CI with a trend report (bugs found, consistency, cost per run).

## Setup

Requires Python 3.12. Copy `.env.example` to `.env` and set your Anthropic API key.
Run instructions will follow as components land.
