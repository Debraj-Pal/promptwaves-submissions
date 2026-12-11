# SignalDesk: Find the signal. Ignore the noise.

## Participant
- **Name:** Arnav Mishra
- **GitHub:** @arnav-rishi
- **Team:** Solo
- **Teammates:** None

## Project
- **Repository:** https://github.com/arnav-rishi/signaldesk
- **Demo / video:** https://youtu.be/EymB4Bg_TeE (live website: https://signaldesk-blond.vercel.app/)

### Problem
First-time Indian retail investors get flooded with news, forum tips, rumours and filings, and cannot tell which of it is real or how much it should change their view of a stock. Worse, AI tools that read this material can be fooled: a fake rumour or a hidden instruction inside a PDF can quietly steer the answer. I wanted an AI research desk that is right, shows its sources, and is hard to manipulate, so a beginner gets a calibrated probability they can inspect instead of a confident guess.

### Approach
Content flows one way: live sources, then a trust gate, then a ledger of verified facts. Only facts in that ledger can move the forecast.

- **Live data only:** NSE India's official MCP server for live quotes, yfinance for 5 years of prices, NSE corporate filings (PDF text), RBI and SEBI RSS, Economic Times and Google News. Every document stores its publisher, URL, fetch time and a trust tier set by domain.
- **Integrity gate (plain code, no LLM):** a scanner neutralises hidden or injected instructions (for example white 1-pt text in a PDF), rumour rules quarantine unverified allegations, and a corroboration rule is enforced in code. Quarantined and sanitised items never reach the debate.
- **Citations:** an LLM extractor with no tools turns documents into claims. Each claim must carry a doc id, character span and exact quote; the verifier checks them against the source text, and failed claims are dropped and counted ("N of M claims verified").
- **Debate:** four agents (Bull, Bear, Risk skeptic, Macro) argue over the ledger and a Judge forms the thesis.
- **Forecast:** a regularised logistic-regression prior (walk-forward validated) plus evidence-linked log-odds shifts, clamped to ±0.4 per item and ±1.0 in total, with probability held to 5-95%. The output is "X% likely to beat NIFTY 50 over 4 weeks" with an 80% interval. No language model can set a probability.
- **Risk manager:** deterministic position caps, a drawdown check, four stress tests and a trade check for the paper portfolio.
- **Explainability:** plain-language explanations in English and Hindi, a Hindi voice (Gnani.ai Vachana TTS), WCAG 2.2 AA with zero axe violations on all 7 pages, and a Judge Console to run real, fake and poisoned shocks live.

### Tech stack
Python 3.11, FastAPI, SQLite, scikit-learn, pandas, Anthropic Claude (`claude-haiku-5-5`) behind a provider-agnostic wrapper with an input-hash cache, NSE India MCP, yfinance, Gnani.ai TTS, React, TypeScript, Vite, Vitest, Playwright and axe, GitHub Actions CI, Vercel (frontend) and Render (backend).

## My contribution
I was the sole builder and decision-maker. I set the product concept and its non-negotiable rules: live market data only, a code-computed probability that no model can override, quarantine for unverified rumours, and honest reporting of results. I directed the architecture and the module split (ingest, integrity gate, evidence, agents, forecast, risk, explain), chose the data sources and probed which ones to reject (BSE, Moneycontrol and Upstox were dropped for access or licensing reasons), and chose Gnani.ai for the Hindi and English voice. I built the app and took the help of AI assistant wherever needed, reviewing every step, ran it end to end on live data, supplied the API keys, deployed it to Vercel and Render, and produced and narrated the demo video.

## What I learned
Trust in an AI system is a design property, not a prompt. Instead of asking the model to "ignore injections" or "be careful with numbers", I took away its ability to do harm: it cannot set a probability, cannot see unverified items, and cannot exceed a risk limit, because those steps are plain code. The result is that a fake rumour and a poisoned PDF change the forecast by exactly 0.0 points, by construction rather than by luck.

My most unexpected result was an honest one: the quant prior has no demonstrated skill (out-of-sample Brier 0.2546 against the 0.25 coin-flip baseline, 50.8% hit rate over about 4,800 walk-forward predictions). I published that number instead of tuning it away, and it changed the product. SignalDesk now treats "I'm barely better than a coin flip, and here is the evidence" as a feature a beginner can rely on. A smaller lesson: newer reasoning models spend part of `max_tokens` before the visible answer, which silently truncated my JSON, so the client now budgets 3x tokens and retries with a doubled budget. Next, I would backtest the evidence and debate layers, which have no historical test yet.
