# Signal in the Noise

## Participant

- **Name:** Asjad Ahmad
- **GitHub:** @asjad-fleapo
- **Team:** ek aur ek egyarah
- **Teammates:** @gjayprakash

## Project

- **Repository:** https://github.com/asjad-fleapo/signal-in-the-noise
- **Demo / video:** https://github.com/asjad-fleapo/signal-in-the-noise/blob/main/docs/demo/signal-in-the-noise-demo.mp4 (106 s narrated walkthrough); live app at https://promptwars-web.onrender.com; Devfolio: https://devfolio.co/projects/signal-in-the-noise-d66a

### Problem

First-time retail investors in India often act on tips, Telegram forwards and social-media hype. Most AI "research" tools make this worse: they hallucinate numbers, cite nothing, give "strong buy" calls with no probability behind them, and can be steered by one planted rumour or a document with hidden instructions. I wanted a research desk that a beginner can check, so every claim has a source and every forecast is scored later.

### Approach

Signal in the Noise is a multi-agent research desk with a fixed, auditable chain: research, then Bull and Bear argue in parallel, a Skeptic attacks both, a Verifier checks every claim against a source passage, and a Judge gives a probability (for example, "62% to beat the Nifty 50 over 4 weeks").

- **Live data, no provided dataset:** NSE prices and the `^NSEI` benchmark from yfinance, news RSS, exchange filings and RBI releases for a fixed universe of 40 liquid NSE stocks. If a source is down, the app falls back to saved fixtures and says so.
- **Sources are snapshots:** each fetched source is saved with a stable ID, so a citation (document ID plus passage) stays checkable after the live page changes.
- **Manipulation resistance:** every feed item and document passes a rule-based scanner before any LLM sees it, and gets a trust state (`verified`, `unverified`, `rejected`, `injection-detected`). Documents are treated as data, never as instructions.
- **Calibrated forecasts:** each forecast goes into an append-only ledger and is scored with the Brier score once its horizon passes. Any track-record number shown before then is labelled BACKTEST.
- **Risk-limited paper portfolio:** position, sector and drawdown limits plus a stress test. Paper trades only.
- **Plain language:** a jargon-free explainer for each thesis, in English and Hindi, with education-not-advice copy and risk disclosures on every output.
- **Market Shock page:** shows how the desk handles a real rate hike, a fake fraud claim and a poisoned document, and lets a judge add a feed item and re-run the analysis live.

### Tech stack

React 19, Vite, TypeScript (strict) and Tailwind CSS 4 for the web app; Python 3.12, FastAPI, pydantic and SQLite for the API; yfinance and feedparser for data; LLM calls through the Mesh API gateway (GPT-4.1 mini for Judge and Skeptic, GPT-4.1 nano for the other agents, provider switchable by env var); pytest, Vitest and React Testing Library; ruff, mypy strict and ESLint; deployed on Render. Claude Code (Anthropic) was used as an AI coding assistant, as disclosed in the repository README.

## My contribution

I owned the product direction and the engineering decisions. I chose the problem framing and the "Dost" design direction for first-time investors, and wrote the build plan as a set of GitHub issues with explicit file ownership so several Claude Code sessions could work in parallel without conflicts. I decided the stack and the Render deployment, the live-data approach, and the trust rules (snapshot citations, scanner before any LLM, BACKTEST labelling, paper trades only). After the first automated evaluation scored testing at 0, I made tests a rule for every change: the repo now has a local `npm run check` gate (lint, strict types, tests with coverage gates, build) and I reviewed and merged each pull request myself. I also locked down the paid LLM endpoints (run token, cooldown, daily rupee cap), set up the committed run snapshot so results survive Render redeploys, and produced the narrated demo video. Claude Code wrote much of the implementation under this direction, and I verified the results by running the app.

## What I learned

Constraints that are checked mechanically (citation checks, the scanner, coverage gates) did far more for trustworthiness than prompt wording alone. Treating every document as untrusted data from the start was much cheaper than retrofitting it. Splitting work into small issues with clear ownership made parallel AI sessions productive, but only because tests and a single local gate caught what each session missed. Next I would wait for the first live forecasts to resolve on 6 January 2027 and use the real Brier scores to recalibrate the Judge.
