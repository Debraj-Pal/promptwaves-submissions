# Kavach: an AI research desk for Indian stocks that is right, sourced and hard to fool

## Participant

- **Name:** Heet Parikh
- **GitHub:** @Heet-P
- **Team:** Solo
- **Teammates:** None

## Project

- **Repository:** https://github.com/Heet-P/kavach-research-desk
- **Demo / video:** Live app https://kavach-jt2g.onrender.com · Video: https://youtu.be/vaJuheNNjHI?si=T8RRFAbZefz8l5BW

### Problem

First-time investors in India pick stocks from tips, hype and headlines. AI research tools look like the fix, but they invent numbers, cite nothing and believe whatever they read, including rumours and instructions planted in documents. I wanted a research desk that a beginner could trust because the model never has the last word on facts.

### Approach

Kavach researches 12 NSE stocks on live data.

- **Firewall.** Every feed item passes a six-layer firewall before any agent sees it:
  - injection and hidden-text scanning
  - hype and coordinated-post detection
  - source trust tiers
  - URL checks
  - verify-first for allegations
  - an LLM second opinion that can add flags but never clear them
- **Debate.** Bull, Bear and Skeptic agents (Gemini) debate in two rounds. Every claim must carry a document id and a verbatim quote.
- **Citation check in code.** Code checks that the quote exists in the cited document and that every number in the claim appears in the quote. Failing claims are struck out and never reach the next round or the Judge.
- **Forecast.** The Judge commits to the probability that the stock beats the NIFTY 50 over 4 weeks. It starts from a backtested base rate and its shift is capped in log-odds. The walk-forward backtest shows history alone is a coin flip (Brier 0.2505 vs 0.2500), so the forecast moves only on verified evidence.
- **Risk-checked paper trades.** Limits are ≤10% per stock, ≤25% per sector and ≥10% cash. Trading halts after a 15% drawdown, and there are five stress tests.
- **Shock drill.** Runs a real RBI hike, a fake fraud rumour and a poisoned document through the live firewall.
- **Plain language.** A plain English and Hindi explainer, with voice playback.

Live data: Yahoo Finance prices and fundamentals; NSE filings, RBI and SEBI RSS feeds; ET, Mint and Google News.

### Tech stack

Python 3.13, FastAPI, Google Gemini (google-genai), yfinance, pandas, numpy, pydantic, pypdf, vanilla JavaScript (ES modules), TradingView Lightweight Charts, Docker on Render, GitHub Actions, pytest, Playwright with axe-core, ruff, mypy.

## My contribution

I built the whole project solo, with Claude Code as a pair-programming assistant (disclosed in the repo's AI_DISCLOSURE.md). I designed the core rule that code, not the model, decides what counts as a fact, and I built the pieces that enforce it:

- the citation verifier that blocks invented numbers;
- the six-layer manipulation firewall and the verify-first rule for allegations;
- the bounded log-odds forecast on a backtested base rate, with an honest walk-forward calibration;
- the paper-trading risk engine with position limits, stress tests and a drawdown halt;
- the shock drill and the grounded "what changed since the last run" explanation.

I also designed the broker-style interface, made it pass axe-core WCAG checks, wrote 84 tests, set up CI and deployment, and produced the demo video.

## What I learned

Asking a model for citations is not enough. It will happily quote text that isn't there, so the check has to live in code, and checking numbers against the quote caught more hallucinations than fuzzy text matching alone. The backtest was humbling: history alone has almost no edge, and showing that number openly made the product more honest. Next I would score the LLM-adjusted forecasts as the ledger resolves and widen the stock universe.
