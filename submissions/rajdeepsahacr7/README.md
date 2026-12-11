# PromptWaves Research Desk — Signal in the Noise

## Participant
- **Name:** Rajdeep Saha
- **GitHub:** rajdeepsahacr7
- **Team:** Rajdeep Saha
- **Teammates:** None

## Project
- **Repository:** https://github.com/rajdeepsahacr7/promptwaves-research-desk
- **Demo / video:** https://promptwaves-research-desk.onrender.com

### Problem

Retail investors following Indian equities have to make sense of market prices, financial news, rumours and macroeconomic events spread across many sources. Unverified claims, duplicated headlines and malicious prompt-injection content can distort that research. PromptWaves Research Desk aims to make this process more transparent by screening evidence, connecting claims to source passages and presenting a clearly labelled, simulated research view rather than automated real-money trading.

### Approach

PromptWaves is a Python/FastAPI research application focused on seven NSE stocks—RELIANCE, TCS, INFY, HDFCBANK, ICICIBANK, SBIN and ITC—and compares its four-week outlook with the NIFTY 50. It collects market prices using Yahoo Finance through `yfinance` (with optional Upstox API v2 historical candles when an access token is configured) and gathers Indian financial headlines from Economic Times, Moneycontrol, Livemint, The Hindu BusinessLine and Google News RSS. If live sources fail, the application can fall back to clearly labelled seed data.

Incoming evidence passes through a multi-layer defence process intended to identify unreliable rumours, coordinated hype, duplicates and prompt-injection attempts. The analysis stage combines Fundamental Bull, Bear/Risk Skeptic, Catalyst & Macro and Technical/Momentum agents. OpenAI, Gemini, Groq, OpenRouter or Anthropic can be configured for the LLM-assisted agents; without a working key, or when a provider fails, the application uses a deterministic fallback. Claims are checked against cited source passages before the Judge forms a thesis. The application then calculates model-based four-week probabilities and updates a rule-bound paper portfolio. Its interface includes a defence log, forecast/debate view, portfolio, beginner explanations and observability information.

### Tech stack

- **Language:** Python
- **Backend/API:** FastAPI, Uvicorn, Pydantic
- **Data and calculations:** yfinance, pandas, NumPy, requests
- **Frontend:** HTML, CSS and JavaScript
- **AI/LLM integrations:** OpenAI, Google Gemini, Groq, OpenRouter and Anthropic (optional; deterministic fallback supported)
- **Testing:** pytest, HTTPX
- **Deployment:** Docker; configured for Render

## My contribution

I helped shape the project’s research workflow and feature requirements, focusing on evidence screening, citation traceability, multi-agent analysis and simulated portfolio updates. I also reviewed the interface and submission requirements, worked through deployment configuration, and refined the project documentation so that its data sources, fallback behaviour and educational limitations are clearly explained.
## What I learned

Building this project highlighted the importance of separating evidence collection from evidence validation and ensuring that analytical claims can be traced back to source passages. I also learned that live data and LLM integrations need explicit status indicators and reliable fallbacks, so users can distinguish live results from fixture data and deterministic analysis. Next, I would continue validating the application with live feeds, improve monitoring of source reliability and test the experience across more deployment environments.

---
