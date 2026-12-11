# SignalMind AI (Signal Desk)

## Participant

- **Name:** Snehal
- **GitHub:** @snehalt-create
- **Team:** CodeCatalyst
- **Teammates:** @Shravani07-tech, @Surudmahajan, @Shankilya

## Project

- **Repository:** https://github.com/Surudmahajan/promptwaves
- **Demo / video:** Live app: https://signalmindai.onrender.com · Demo video: https://youtu.be/SxG5k74SNlA

### Problem

Retail investors in India are flooded with tips, rumours and fake news, and AI research tools can be manipulated by poisoned documents into giving confident but wrong answers. We wanted an AI research desk for NSE stocks that works on live market data, shows evidence for every claim, and cannot be tricked by fake news or prompt injections.

### Approach

SignalMind AI is an adversarial-first, multi-agent research desk built around one rule: **deterministic code decides safety, citations, numbers and risk; LLMs only argue, classify and explain.** For any of 8 NIFTY 50 stocks it runs an 8-stage pipeline (fetch → Gatekeeper → evidence extraction → debate → prior → Judge → explanation → guardrails), fully traced with per-step latency, model, tokens and cost.

- **Live data at runtime, with no static dataset:** live NSE quotes and a 6-month daily window for the stock and the NIFTY 50 benchmark (`^NSEI`) via yfinance (cached 60 s and 15 min), plus up to 15 deduplicated Google News RSS items per stock. Metrics (4-week and 3-month relative returns, 20/60-day annualised volatility, 6-month beta, max drawdown) are turned into a citable tier-1 "market data" document, so every number the agents use has a passage ID.
- **4-stage Gatekeeper, downgrade-only:** (A) Unicode NFKC normalisation and zero-width-character stripping, then regex detection of prompt injections, HTML comments, CSS-hidden text, base64 payloads and Hindi/Marathi injection phrases, which leads to quarantine; (B) domain-based trust tiers 1–3; (C) material claims (fraud, raids, defaults, rate decisions…) are verified only if **≥2 independent tier-1/2 domains report them within 72 hours**; (D) an LLM classifier that can only downgrade a document, never upgrade it. Coordinated hype (≥3 low-trust posts with token-set similarity ≥80 within 24 hours) is flagged automatically.
- **Debate and calibrated forecast:** up to 12 atomic, passage-cited claims feed Bull, Bear and Quant agents running in parallel (3 threads) for 2 rounds, including rebuttals. A code-computed momentum prior, `0.5 + 0.06·tanh(z4w) + 0.04·tanh(z3m)` clamped to [0.38, 0.62], is adjusted by a Judge by at most **±15 percentage points**, giving a probability of beating the NIFTY 50 over 20 trading days, clamped to [0.05, 0.95].
- **Deterministic citation verifier:** every claim must cite a passage from a verified document, match its quote with a fuzzy score ≥85 (rapidfuzz), and contain only numbers present in that passage. Otherwise it is dropped and listed with its reason.
- **Risk engine on a ₹10,00,000 paper book:** volatility-scaled sizing with hard caps of 10% per stock, 30% per sector and 85% invested (≥15% cash), a 2% minimum position, halving of all weights beyond a 15% drawdown, 1-day 95% historical VaR, and 4 stress scenarios (NIFTY −10%, RBI +50 bp, IT −15%, oil +20%), with the book scaled down if the worst case loses more than 12%.
- **Explainability and resilience:** a plain-language summary in English, Hindi and Marathi with gTTS voice; a Shock Console with a before/after diff for live judging; and a 6-model fallback chain across Groq, Gemini and NVIDIA NIM, so the deterministic outputs still render if every LLM is down.

### Tech stack

Python 3.13 · Streamlit · yfinance · Google News RSS (feedparser) · pydantic (typed data models) · pandas / NumPy · rapidfuzz · diskcache (LLM and data caching) · gTTS · pytest · LLMs: Groq (`openai/gpt-oss-120b`, `qwen/qwen3.8-27b`), Google Gemini (`gemini-3.5-flash`, `gemini-3.5-flash-lite`) and NVIDIA NIM (Nemotron) in an automatic fallback chain · deployed on Render · built with Claude Code and Google Antigravity as AI coding assistants.

## My contribution

I was responsible for all the UI and design work.

- **Visual design:** I designed SignalMind AI's interface: a dark, minimal theme with custom typography (Inter, Sora and JetBrains Mono) and a strict colour system in which green, amber and red are reserved for status (verified, unverified, quarantined), so trust is readable at a glance.
- **Information architecture:** I organised the product into 6 sidebar pages (Overview & Analyze, Paper Portfolio, Investigation Room, Sources & Gatekeeper, Trust & Evals, Methodology) and laid out every screen around one question: "why should I trust this number?"
- **Key screens:** the forecast card, which shows the final probability, the code prior and the Judge's ±pp adjustment separately; a 3-column Bull/Bear/Quant debate with rebuttals; clickable citation chips that open the exact source passage, its URL and fetch time; KPI cards for returns, volatility, beta and drawdown; the before/after diff panel in the Investigation Room for live shock tests; and the Trust & Evals view with the adversarial suite score and a token and cost meter.
- **Responsible design:** I kept it a research desk, not a trading app: no buy or sell buttons or order forms, a permanent disclaimer banner on every page, and plain-language summaries for first-time investors in 3 languages (English, Hindi and Marathi), with a listen button.

## What I learned

- In a finance product, design is a trust tool: showing evidence, sources and uncertainty clearly mattered more than showing more charts.
- A small, consistent status-colour system made complex outputs (quarantined documents, dropped claims) understandable instantly.
- Designing for a first-time investor forced every number to have an explanation next to it.
- Next, I would run usability tests with beginner investors, improve the mobile layout, and add accessibility checks for contrast and screen readers.
