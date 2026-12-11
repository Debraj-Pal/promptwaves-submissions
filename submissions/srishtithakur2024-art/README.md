# PromptWaves — Autonomous AI Research Desk for Indian Stocks

## Participant
- **Name:** Srishti Thakur
- **GitHub:** @srishtithakur2024-art
- **Team:** The Hawks
- **Teammates:** @parth-bansal081

## Project
- **Repository:** https://github.com/parth-bansal081/promptwaves-desk
- **Demo / video:** Not available

### Problem
First-time retail investors in India face fragmented financial data, unverified social media rumours, and noisy market commentary when evaluating equities. Without institutional-grade tooling, it is difficult to separate verifiable market evidence from coordinated hype or prompt-injection manipulation while maintaining strict portfolio risk limits.

### Approach
We built an autonomous AI research desk (Next.js frontend, FastAPI backend, SQLite + FTS5) covering 13 Nifty-50 liquid tickers, 30 training tickers, and major indices (`^NSEI`, `^NSEBANK`, `^INDIAVIX`) using `yfinance` 5-year OHLCV/financials, Google News RSS, Indian financial news RSS feeds (Economic Times, Moneycontrol, Livemint, Business Standard), and primary Tier-3 PDFs (filings, transcripts, RBI/CPI releases). Incoming chunks pass through a fail-closed three-layer safety firewall (regex injection filtering, schema-constrained LLM classification, and sanitized `<evidence>` wrapping), trust-tier corroboration rules, and a 5-check citation verifier before reaching three parallel debate agents (Bull, Bear, Risk) and a Judge agent (`gemini-2.5-pro`). An L2-regularized Logistic Regression baseline (walk-forward purged split with Brier-minimizing shrinkage $\lambda$) is combined with a clipped ($\pm 0.10$) evidence-backed LLM nudge, feeding a risk-bounded paper portfolio optimizer (10% max position, 30% max sector exposure, 5% min cash, 15% max drawdown stress test) and plain-language retail explanations.

### Tech stack
Python, FastAPI, Next.js, Tailwind CSS, Recharts, SQLite + FTS5, scikit-learn, `yfinance`, Gemini API (`gemini-2.5-flash`, `gemini-2.5-pro`), Ollama (local OpenAI-compatible LLM)

## My contribution
While my teammate handled the core codebase implementation and repository commits, I focused on product specification, domain research, guardrail test design, and end-to-end validation. I defined the Indian retail investor problem framing, selected the Nifty-50 ticker universe and Indian financial news RSS sources, designed the red-team rumour and prompt-injection test scenarios to stress-test the safety firewall, manually verified citation accuracy and plain-language explanations in the UI, and authored the project documentation and risk/limitation disclosures.

## What I learned
Designing fail-closed ingestion and evidence-wrapping guardrails demonstrated how easily unverified financial feeds or prompt injections can skew multi-agent debates if chunks are not quarantined and verified line-by-line against primary numbers. Combining a calibrated quantitative baseline with a tightly clipped LLM nudge also highlighted the importance of honest Brier-score reporting rather than overconfident predictions. Next, I would integrate official NSE/BSE corporate filing APIs to eliminate aggregator lag and expand the live red-team shock console.
