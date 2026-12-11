# SignalForge

## Participant

- **Name:** LEVIN G MANOJ
- **GitHub:** @nex1223
- **Team:** AMLABERS
- **Teammates:** @shobalsabu668-tech

## Project

- **Repository:** https://github.com/nex1223/SIGNALFORGE-Promptwaves
- **Demo / video:** https://github.com/nex1223/SIGNALFORGE-Promptwaves/releases/tag/promptwaves-submission (2 min 14 s, with captions)

### Problem

AI stock-research tools write confident claims that nobody can trace back to a source, and a
single rumour or a news item containing hidden instructions can swing their forecasts.
PromptWaves asked for a research desk that debates, cites every claim, rejects rumours and
manages a paper portfolio safely. SignalForge is built so that only verified evidence can move a
forecast.

### Approach

A claim starts as an anonymised source passage and goes through Bull, Bear and Forensic readings
to a Judge gate, which compares evidence rather than counting votes. Every factual claim must
match its exact source sentence, or it is rejected. Rumours wait for corroboration, and text that
tries to give the desk orders is quarantined; neither can move a forecast. Accepted evidence
produces a versioned probability and a paper portfolio with position, sector, gross and drawdown
limits enforced in code. A Market Shocks console lets a judge add an event and see the forecast
change, with receipts for both sides of the decision. Everything is stored in an append-only
SQLite ledger. Following the event rules, the desk uses no live or external market data: it only
admits the official dataset, and the included walkthrough runs on synthetic test fixtures because
the official files were not supplied. An optional review path uses a local Ollama model and
cannot change facts, forecasts or weights.

### Tech stack

Python 3.12, FastAPI, Pydantic, SQLite, Uvicorn, Pytest, plain HTML/CSS/JavaScript (no build
step), GitHub Actions CI, optional local Ollama. AI coding assistants: OpenAI Codex and Claude
Code (disclosed in the project README).

## My contribution

I planned the build from the PromptWaves handbook, with a blueprint that mapped its eight
required capabilities to concrete components: the evidence ledger and citation gate, the Bull/Bear/
Forensic/Judge roles, rumour and prompt-injection handling, the forecast registry and the paper
portfolio. I then built the first working version of the desk from that blueprint with OpenAI
Codex: the FastAPI backend, the scoring and portfolio engine, the shock reanalysis and the
browser frontend, about 2,700 lines across 35 files with a test suite. After that I hardened it:
a minimum desk-key length, rate and body-size limits, a CI workflow, a SECURITY.md threat model
and repository rules that keep secrets and the official data out of Git. I redesigned the
frontend with Claude Code so a judge sees the synthetic walkthrough, the Connect flow and the
Market Shocks demo clearly, and I wrote the AI-tool disclosure and chose the project's licence.
My teammate @shobalsabu668-tech built the signal-path figure, the reviewer guide, the HTTP
boundary hardening and the demo video.

## What I learned

Making evidence the only thing that can move a forecast was harder, and far more convincing, than
making the agents sound clever. Because the official dataset never arrived, I learned to build and
test the whole pipeline on synthetic fixtures with an explicit "awaiting dataset" state instead of
faking results. Next I would admit the official files, measure forecast calibration on them, and
run live local-model reviews.
