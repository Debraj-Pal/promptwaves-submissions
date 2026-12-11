# Satya

## Participant

- **Name:** Hasish Infant
- **GitHub:** @hasishinfant
- **Team:** Solo
- **Teammates:** None

## Project

- **Repository:** https://github.com/hasishinfant/satya
- **Demo / video:** Live app: https://satya-sage.vercel.app · Video: https://youtu.be/xBKaFYrMUZg

### Problem

India has passed 21 crore demat accounts, and most first-time investors act on tips from Telegram, WhatsApp and finfluencers. SEBI found that 93% of individual F&O traders lost money between FY22 and FY24. Fake news, rumours and fake "RBI" screenshots spread faster than anyone can check them, and a normal AI chatbot fed that noise repeats it confidently. Satya ("truth") is a research desk that is sourced, calibrated and hard to fool.

### Approach

Satya runs a six-step pipeline for any NIFTY 50 stock and streams every step to the browser:

1. **Researcher** pulls live NSE prices, the NIFTY 50, fundamentals, quarterly results and Yahoo and Google News headlines. Each item becomes a citable evidence chunk with source, link, trust tier and time.
2. **Gatekeeper**, written in code rather than AI, screens everything before any model reads it: injection regex in three languages plus Llama Prompt Guard 2, hidden PDF and HTML text, hype and coordinated posts, and material claims (fraud, raids) that need official confirmation. For user-added links, it opens the page and checks that the page contains the item's numbers and key terms; otherwise the item is downgraded.
3. **Bull, Bear and Skeptic** argue in parallel on three different model families, using accepted evidence only.
4. **Citation checker:** every claim must quote its source word for word, every number must match, and a second model checks that the source supports the claim. Failures are dropped and shown as hallucinations caught. The thesis and the explanations lose any sentence with a figure the evidence does not contain.
5. **Judge:** a probability that the stock beats the NIFTY 50 over 4 weeks. It is half a statistical prior, tested on held-out data (Brier 0.2497 vs 0.2500 for a coin flip, stated openly), and half the judge's view. The judge can only move the number with cited steps capped at 8 points each, and a reasoning chart shows the full ladder from 50% to the final number.
6. **Risk manager:** a paper portfolio with 10% per stock, 30% per sector, a volatility cap, 8% stops, VaR / ES and stress tests (RBI hike, NIFTY -10%, sector crash). A paper-trade ledger records trades with costs and P&L.

Judges can add an item to the news feed and re-run. "What changed" explains in numbers how the forecast moved and why. Everything is explained in plain English or Hindi, with disclaimers on every screen. Models (Groq free tier): `openai/gpt-oss-120b`, `openai/gpt-oss-20b`, `qwen/qwen3.8-27b` and `meta-llama/llama-prompt-guard-2-86m`, with failover to rule-based picks when the quota is spent.

### Tech stack

Python, FastAPI, Groq (gpt-oss-120b, gpt-oss-20b, Qwen, Prompt Guard 2), yfinance, Google News RSS, pandas, NumPy, React, Vite, Vercel serverless, NDJSON streaming, pytest, Vitest, Playwright, ruff, pyright, GitHub Actions.

## My contribution

I built Satya solo, end to end. I designed the agent pipeline and wrote the code-first Gatekeeper: injection screening, hidden-text extraction, trust tiers, rumour corroboration and the live link check. I also wrote the citation checker (verbatim quotes, number matching, figure checks on free text) and the hybrid forecast, which combines a statistical prior with capped, cited judge steps and a held-out backtest. Then the risk manager with stress tests and the paper-trade ledger, and the React UI with the live Evidence Flow diagram, the reasoning chart, "What changed" and the English/Hindi explainer. I also set up model failover to stay within Groq's free tier, the security hardening (CSP, rate limits, signed memos), the CI with 185 pytest, 110 Vitest and 15 Playwright tests, and the Vercel deployment.

## What I learned

Defences against manipulation have to live in code, not in prompts: an open-weight model can be talked out of a prompt rule, but not out of a regex, a quote check or a page check. Being honest about forecast skill (a coin-flip-level Brier) turned out to be a strength, because the value is in calibration and transparency, not bold claims. The free-tier quota was the biggest operational risk. Next I would add a backup model provider, publish a fixed attack suite with its miss rate, and add more Indian languages and voice.
