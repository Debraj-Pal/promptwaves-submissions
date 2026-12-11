# Stock-Deck

## Participant
**Name:** Arnab Samanta
**GitHub:** @ArnabSamanta-dev
**Team:** Solo
**Teammates:** None

## Project
**Repository:** https://github.com/ArnabSamanta-dev/Stock-Deck
**Demo / video:** https://drive.google.com/file/d/1jV8N3R3L8VKKYDzBXuSfKKlsAbGQqV72/view?usp=drive_link

### Problem
First-time Indian retail investors often face noisy market narratives, unverified rumours, and one-sided or ungrounded AI summaries when researching stocks. Without strict source verification, manipulation screening, and downside checks, misleading feeds or unchecked concentration risk can distort investment research. Stock-Deck addresses this by grounding company research in verbatim official citations, filtering prompt injections and coordinated hype, and managing a deterministic paper portfolio with transparent plain-language explanations.

### Approach
The system runs a seven-stage pipeline combining quarantined screening, verbatim verification, multi-agent debate, calibrated forecasting, and deterministic portfolio risk management:
- **Live Market Data & Features:** Fetches ~1 year of daily OHLCV bars and quotes for `RELIANCE.NS`, `HDFCBANK.NS`, `TCS.NS`, `SUNPHARMA.NS`, and benchmark `^NSEI` in priority order (`NSE MCP` -> `yfinance` -> local disk cache) and computes deterministic technical, relative-strength, and beta features.
- **Quarantined Screening & Guardrails:** Treats all incoming news, filing snippets, and judge-injected feed items as untrusted data—normalizing Unicode/homoglyphs, stripping prompt injections (English, Hindi, Hinglish, and Bengali) and hidden markup, clustering near-duplicate coordinated campaigns, and enforcing channel-based trust tiers.
- **Verification & Debate:** Verifies claims against an Okapi BM25 evidence store seeded with verbatim RBI Monetary Policy statements (Oct & Dec 2026) and NSE corporate actions using deterministic matchers and `gemini-3.8-flash` (temperature 0) with strict substring quote validation. A capped `FactSheet` (max 30 facts) is then debated concurrently by `BullAgent`, `BearAgent`, and `ForensicSkepticAgent` (`gemini-3.5-flash-lite`) using only grounded `fact_ids`, before a Chief Research Judge (`gemini-3.8-flash`, with automatic fallback across `gemini-3.7-flash` through `gemini-2.5-flash`) synthesizes a verdict.
- **Calibration & Deterministic Risk Engine:** Blends Judge and quantitative probabilities (0.75 / 0.25), clamps outputs to `[0.35, 0.65]` with evidence shrink factors, redacts any advisory phrasing via an output linter, and manages a virtual ₹10,00,000 paper portfolio enforcing 25% position caps, 40% sector caps, 10% minimum cash, VaR/CVaR metrics, stress scenarios, and automatic de-risking on -8% drawdown breaches.

### Tech stack
Python 3.11+, FastAPI, React, Vite, Tailwind CSS, Gemini API (`gemini-3.8-flash`, `gemini-3.5-flash-lite`, fallback chain), NSE MCP (`mcp.nseindia.in`), yfinance, Okapi BM25, pytest, Web Speech API

## My contribution
As a solo participant, I designed and built the entire end-to-end architecture of Stock-Deck—from the FastAPI backend, SSE streaming pipeline, and React/Tailwind dashboard to the multi-stage security sanitizer, coordination detector, and Okapi BM25 verbatim evidence verifier. I implemented the `FactSheet` grounding constraints, the concurrent Bull/Bear/Forensic Skeptic debate agents and Chief Research Judge workflow, the probability calibration and output linter modules, and the deterministic ₹10,00,000 paper portfolio risk engine, alongside an offline red-team and pytest verification suite.

## What I learned
Separating untrusted feed ingestion from downstream LLM reasoning with deterministic sanitization, channel-based trust tiers, and strict `fact_id` substring checks worked reliably to block prompt injections and hallucinated citations even under red-team and judge-injected stress tests. Relying solely on live external endpoints proved fragile due to rate limits and unadjusted vs. adjusted bar differences, which made the prioritized `NSE MCP -> yfinance -> local disk cache` fallback chain and prewarmed evidence store essential. Next, I would expand ticker coverage beyond the initial Nifty 50 subset and add automated live corporate-action ingestion.
