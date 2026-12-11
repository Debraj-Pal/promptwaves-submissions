# SignalMind AI (Signal Desk)

## Participant

- **Name:** Shravani Mayekar
- **GitHub:** @Shravani07-tech
- **Team:** CodeCatalyst
- **Teammates:** @Surudmahajan, @snehalt-create, @Shankilya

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

Python 3.12 · Streamlit · yfinance · Google News RSS (feedparser) · pydantic (typed data models) · pandas / NumPy · rapidfuzz · diskcache (LLM and data caching) · gTTS · pytest · LLMs: Groq (`openai/gpt-oss-120b`, `qwen/qwen3.8-27b`), Google Gemini (`gemini-3.5-flash`, `gemini-3.5-flash-lite`) and NVIDIA NIM (Nemotron) in an automatic fallback chain · deployed on Render · built with Claude Code and Google Antigravity as AI coding assistants.

## My contribution

I came up with the core idea and did the planning, then built the working engine.

- **Idea and planning:** I defined the product (a manipulation-resistant research desk for Indian equities on live data) and wrote the build plan as 6 phases with test checkpoints, mapped to the hackathon's 6 scoring criteria. I set the system's core rules: deterministic code owns safety, citations, numbers and risk, and the LLM is only allowed a bounded ±15 pp adjustment.
- **Building:** working phase by phase with Claude Code, I implemented the live data layer (yfinance quotes, 6-month windows, beta, volatility and drawdown metrics) and the RSS news layer with domain-to-trust-tier mapping and deduplication; the 4-stage Gatekeeper, including NFKC normalisation, zero-width detection, base64 rescanning and Hindi/Marathi injection patterns; the citation verifier (passage ID, fuzzy quote ≥85, number matching); the momentum prior with the bounded Judge; the parallel Bull/Bear/Quant debate with a rebuttal round; the risk engine (vol-scaled sizing, 10/30/85% caps, 95% VaR, 4 stress tests); the Shock Console; and the Hindi/Marathi explainer with voice.
- **Testing and hardening:** I backed the build with 312 automated tests and a 32-case adversarial suite (32/32 passing). I then ran a full live test pass with real Groq, Gemini and NVIDIA keys and fixed about 20 bugs, including a rate-limit-aware fallback chain (Groq's free tier allows about 8k tokens/min, while one analysis needs about 20–25k), valid claims being dropped over Unicode hyphens and publication dates, a filter for numbers the LLM invented, and a thread race that closed API clients mid-request. In live tests a real RBI rate-hike shock moved a bank stock's forecast from 60% to 52% with cited reasons, while the fake-fraud and poisoned-document shocks left the forecast unchanged.

## What I learned

- Making safety deterministic and the LLM "downgrade-only" was the single best design decision: it made the system hard to manipulate and easy to test, because every defence has a unit test.
- Free-tier limits shaped the architecture more than the prompts did: caching, fallbacks and graceful offline modes were what kept a 25k-token pipeline alive.
- LLMs invent numbers confidently, so a deterministic number check on every claim is essential in finance.
- Next, I would score the logged forecasts with the Brier score once their 20-day horizon passes, and add exchange-filing (NSE/BSE) feeds for faster verification.
