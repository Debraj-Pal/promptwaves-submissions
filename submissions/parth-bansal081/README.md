# PromptWaves — Autonomous AI Research Desk for Indian Stocks

## Participant
- **Name:** Parth Bansal
- **GitHub:** @parth-bansal081
- **Team:** The Hawks
- **Teammates:** @srishtithakur2024-art

## Project
- **Repository:** https://github.com/parth-bansal081/promptwaves-desk
- **Demo / video:** Not available

### Problem
First-time retail investors in India face fragmented financial data, unverified social media rumours, and noisy market commentary when evaluating equities. Without institutional-grade tooling, it is difficult to separate verifiable market evidence from coordinated hype or prompt-injection manipulation while maintaining strict portfolio risk limits.

### Approach
We built a full-stack autonomous AI research desk (Next.js frontend, FastAPI backend, SQLite + FTS5) covering 13 Nifty-50 liquid tickers, 30 training tickers, and major indices (`^NSEI`, `^NSEBANK`, `^INDIAVIX`) using `yfinance` 5-year OHLCV/financials, Google News RSS, Indian financial news RSS feeds (Economic Times, Moneycontrol, Livemint, Business Standard), and primary Tier-3 PDFs (filings, transcripts, RBI/CPI releases). Incoming chunks pass through a fail-closed three-layer safety firewall (regex injection filtering, schema-constrained LLM classification, and sanitized `<evidence>` wrapping), trust-tier corroboration rules, and a 5-check citation verifier before reaching three parallel debate agents (Bull, Bear, Risk) and a Judge agent (`gemini-2.5-pro`). An L2-regularized Logistic Regression baseline (walk-forward purged split with Brier-minimizing shrinkage $\lambda$) is combined with a clipped ($\pm 0.10$) evidence-backed LLM nudge, feeding a risk-bounded paper portfolio optimizer (10% max position, 30% max sector exposure, 5% min cash, 15% max drawdown stress test) and plain-language retail explanations.

### Tech stack
Python, FastAPI, Next.js, Tailwind CSS, Recharts, SQLite + FTS5, scikit-learn, `yfinance`, Gemini API (`gemini-2.5-flash`, `gemini-2.5-pro`), Ollama (local OpenAI-compatible LLM)

## My contribution
I architected, implemented, and committed the core full-stack codebase for the research desk. On the backend, I built the FastAPI service (`backend/app/`), the SQLite + FTS5 ingestion pipeline (`fetch_prices.py`, `fetch_financials.py`, `fetch_news.py`), the cache-first LLM gateway (`llm.py`), the three-layer safety firewall and 5-check citation verifier, and the multi-agent debate and judge orchestration. I also implemented the L2-regularized Logistic Regression baseline with walk-forward validation, the risk-bounded paper portfolio optimizer and stress-testing module, the automated test suites, and the Next.js frontend dashboard and deployment configuration.

## What I learned
Enforcing fail-closed ingestion and line-by-line citation verification prevented unverified news chunks and red-team prompt injections from corrupting agent outputs. Combining a walk-forward Logistic Regression baseline with a tightly clipped LLM nudge also demonstrated why honest Brier-score calibration matters far more than overconfident directional predictions. Next, I would add official NSE/BSE filing feeds to reduce aggregator latency and expand real-time shock simulations.
