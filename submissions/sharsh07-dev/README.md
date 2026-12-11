
# ARTHIQ
## Participant
- **Name:** Harsh Shinde
- **GitHub:** sharsh07-dev
- **Team:** Solo
- **Teammates:** None
## Project
- **Repository:** https://github.com/sharsh07-dev/PromptWars-09dec.git
- **Demo / video:** https://youtu.be/mGbWg6lo-x8?si=v300_NSnUDXWcXoJ
### Problem

93% of individual F&O traders lost money in India during FY22–FY24, highlighting the risks of uninformed trading.

₹1.81 lakh crore in combined net losses were incurred by individual F&O traders over these three years.

71% of individual intraday traders in the equity cash segment incurred losses in FY23.

₹2 lakh average loss per loss-making trader over FY22–FY24 demonstrates the financial impact of poor trading decisions.

Retail investors face information overload, misleading financial news, unverified stock tips, and AI-generated analysis without reliable evidence.

Existing AI tools often lack source-level verification, adversarial misinformation detection, forecast accountability, and portfolio-level risk controls.

### Approach
### How It Works

- **9+ Data Integrations:** Collects Indian market data and financial intelligence from NSE MCP, Yahoo Finance, NSE Corporate RSS, RBI, SEBI, SEC EDGAR, Google News RSS, GDELT, and Yahoo Finance RSS.
- **1–3 Minute Market Data Delay:** Uses exchange-delayed NSE quotes, with explicit provider timestamps, retrieval timestamps, and staleness indicators instead of falsely claiming tick-level real-time data.
- **18 Months of Historical Data:** Uses split-adjusted NSE Bhavcopy OHLCV data for historical market analysis and quantitative forecasting.
- **Evidence Traceability:** Assigns unique `EV_xxx` identifiers to source passages, allowing financial claims to be traced back to their supporting evidence.
- **4-Agent Research Architecture:** Runs 3 independent agents (Bull, Bear, Quant) in parallel, followed by 1 Consensus Judge to evaluate evidence, disagreements, and risks.
- **4 LLM Providers:** Gemini 2.5 Flash (primary), Groq GPT-OSS 120B, xAI Grok 3 Mini, and OpenAI GPT-4o Mini, with automatic provider failover and deterministic fallback.
- **7 Quantitative Features:** Uses excess returns (20d/60d), annualized volatility, SMA20 distance, RSI14, 60-day drawdown, and benchmark-relative volume.
- **20-Day Forecast Horizon:** Implements expanding-window L2 Logistic Regression with a 20-trading-session label embargo and Platt probability calibration against NIFTY 50.
- **160-Session Minimum History:** Requires sufficient aligned historical data; otherwise, the forecasting engine falls back to the historical base rate or returns `ABSTAINED`.
- **3-Layer Verification:** Validates evidence IDs, checks numerical claims against referenced passages, and rejects unsafe or unsupported LLM outputs.
- **0.58 Jaccard Threshold:** Clusters near-duplicate news articles to identify syndicated stories and reduce false multi-source confirmation.
- **Deterministic Risk Limits:** Enforces maximum 10% exposure per stock and 25% per sector, independently of LLM recommendations.
- **4.5-Second LLM Timeout:** Implements provider timeouts and fallback handling to maintain research availability during inference failures.
- **3 Languages:** Supports English, Hindi, and Marathi with browser-native voice narration and PWA-based offline report access.

### Tech Stack

| Component | Technology | Purpose |
|---|---|---|
| Frontend | React 19, TypeScript 5.7 | Responsive, type-safe research dashboard |
| Styling & Charts | Tailwind CSS 4, Recharts | Financial visualizations and UI |
| State Management | Zustand 5, TanStack Query 5 | Client state and market-data fetching |
| PWA | Vite 6, Workbox | Installability and offline report access |
| API Backend | Node.js 24, Vercel Serverless | Lightweight API and deterministic engines |
| AI Orchestration | Python 3.11+, FastAPI, LangGraph | Parallel agents and research workflow |
| Data Validation | Pydantic v2 | Structured AI outputs and schema validation |
| LLM APIs | Gemini, Groq, xAI, OpenAI | Multi-provider AI inference |
| ML Engine | scikit-learn, Logistic Regression | Statistical forecasting and calibration |
| Database | Neon PostgreSQL, SQLAlchemy, asyncpg | Persistent research, audit logs, and portfolios |
| Financial Data | NSE MCP, Yahoo Finance, SEC EDGAR | Market telemetry and financial fundamentals |
| Document Processing | PyMuPDF, Zlib | PDF and filing extraction |
| Security | SSRF guards, Unicode sanitization, Jaccard clustering | Input protection and misinformation detection |
| Testing | pytest, Vitest, Playwright, Node Test Runner | Backend, frontend, and end-to-end testing |
| Code Quality | Ruff, mypy, pytest-cov, c8, axe-core | Static analysis, coverage, and accessibility |
| CI/CD | GitHub Actions, Vercel | Automated testing and deployment |

### Key Engineering Differentiators

- **Evidence before generation:** LLMs cannot introduce arbitrary financial numbers without verifiable evidence.
- **Independent forecasting:** Stock probabilities are calculated by a statistical model, not invented by an LLM.
- **Abstention over hallucination:** The model can refuse to forecast when historical evidence is insufficient or unreliable.
- **Adversarial input protection:** External PDFs, filings, and news are treated as untrusted data.
- **AI cannot override risk controls:** Portfolio limits are enforced by deterministic backend logic.
- **Financial auditability:** PostgreSQL stores research runs, forecasts, paper trades, and shock-test audit records.

## My contribution
I personally architected and built ARTHIQ end-to-end, including its React PWA, Node.js APIs, FastAPI/LangGraph agents, and Neon PostgreSQL database. I integrated financial data sources, developed the Bull-Bear-Quant debate and Consensus Judge, implemented the walk-forward forecasting model, and added evidence-based citations, hallucination checks, portfolio risk limits, security safeguards, and multilingual accessibility..
-->
## What I learned

Building ARTHIQ taught me how to combine financial data, AI agents, forecasting models, and risk controls into one system. Evidence-based analysis, multi-agent debate, and deterministic validation worked well, while data delays, inconsistent model outputs, and integration complexity were challenging. Next, I would improve forecast validation with more historical market data, expand testing across market conditions, and strengthen production monitoring.
