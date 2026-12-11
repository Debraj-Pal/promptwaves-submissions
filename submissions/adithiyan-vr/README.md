# Sift
## Participant
- **Name:** Adithiyan V R
- **GitHub:** @adithiyan-vr
- **Team:** Nova Core
- **Teammates:** @adithiyan-vr , @asifshaa0 , @Jazeemanwar
## Project
- **Repository:** https://github.com/adithiyan-vr/hack-1-01
- **Demo / video:** https://www.youtube.com/watch?v=PWAEZ3Dbfbo
### Problem
First-time Indian retail investors constantly navigate noisy stock tips, forwarded WhatsApp/Telegram rumours, and AI chat tools that hallucinate numbers, fall for hidden prompt injections, and give confident buy/sell advice without showing uncertainty or portfolio risk.
### Approach
Sift separates AI reasoning from deterministic verification and quantitative math: Python code gathers live market/news sources, scrubs untrusted inputs for prompt injections, enforces strict verbatim and mathematical citation checks, runs quantitative forecasting and portfolio risk math, and audits every outbound string before it streams via Server-Sent Events (SSE) to the React UI.
### Tech stack
Frontend: React, TypeScript, Vite, Tailwind CSS, Recharts
Backend & ML: Python, FastAPI, Pydantic, pandas, scikit-learn, yfinance
AI, Search & Media: OpenAI, Tavily, HyperFrames (used via /brag for the launch video)
Database, Auth & Hosting: Supabase, PostgreSQL, Netlify
## My contribution
As **(Backend & Data)**, I architected and implemented the core FastAPI platform, live NSE market data layer, quantitative ML forecast engine, paper-portfolio guardrails, deterministic risk engine, and deployment configuration:
- **FastAPI Core, Auth & Ops (`apps/api/app/`):** Built `main.py` with structured request-ID logging, strict `ALLOWED_ORIGINS` CORS configuration, standardized error envelopes, Supabase JWT authentication (`auth/jwt.py`), thread-safe TTL caching (`cache.py`), per-user rate limiting (`ops/rate_limit.py`), AI activity logging (`ops/activity.py`), and operational scripts (`scripts/warmup.sh`, `check_secrets.sh`, `check_repo_size.sh`).
- **Live NSE Market & News Adapters (`market/`):** Built multi-tier quote, history, movers, index, IST market-status, and NIFTY 50 alias-search pipelines (`adapters.py`, `nifty50.py`, `news_client.py`) using `yfinance` intraday/daily feeds (`fast_info` + 1m tick overlays) with `nsetools` and compact `snapshot.json` fallbacks. Evaluated and formally decided **not** to integrate `FinancialData.net` or `Alpha AI` due to missing free-tier NSE exchange coverage.
- **Calibrated ML Forecast Engine (`forecast/`):** Built the 7-feature rolling equity pipeline (`features.py`), calibrated `LogisticRegression` + `IsotonicRegression` model (`model.py`), expanding walk-forward backtesting with a 20-day embargo (`backtest.py`), forecast outcome resolver (`resolver.py`), and bounded `±10 pp` LLM adjustment clamp (`5%–95%`).
- **Paper Portfolio & Deterministic Risk Engine (`portfolio/`, `risk/`):** Built the `₹1,00,000` simulated portfolio engine (`portfolio/engine.py`) with server-side limit enforcement (`config/limits.yaml`: `20%` stock cap, `35%` sector cap, `5%` cash floor, `5–12` holdings), plus deterministic non-LLM analytics (`risk/engine.py`) for drawdown, 1-year beta vs `^NSEI`, annualized volatility, HHI diversification, pairwise correlations, rate-hike sensitivities (`risk/sensitivities.yaml`), stress scenarios, and shock-diff hooks.
- **Deployment & Integration:** Configured Netlify (`netlify.toml`) and Render (`render.yaml`, `Procfile`) deployments, verified backend integration test coverage (`pytest`), and documented the system end to end.
## What I learned
## (Backend & Data)
Designing a tiered market-data pipeline with `yfinance` intraday overlays, `nsetools` fallback, and deterministic non-LLM math kept portfolio limits, risk metrics, and walk-forward forecast backtests reliable and reproducible. Relying initially on single free feeds and loose fallback heuristics caused delayed or sparse news and ticker responses under rate limits, so switching to TTL/stale-while-revalidate caching and verifying NSE coverage limitations upfront (`FinancialData.net` / `Alpha AI`) saved significant debugging time. Next, I would integrate an official real-time NSE market/filing WebSocket feed and scheduled background Postgres jobs for automated intraday snapshot refreshes.
