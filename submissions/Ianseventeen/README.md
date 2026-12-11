# Signal Desk

## Participant

- **Name:** Ian de Morais Costa
- **GitHub:** @Ianseventeen
- **Team:** Solo
- **Teammates:** None

## Project

- **Repository:** https://github.com/Ianseventeen/signal-desk
- **Demo / video:** https://youtu.be/piEyMVZVa3I (live app: https://signal-desk.streamlit.app/)

### Problem

First-time retail investors in India often decide from tips, social media hype and headlines, with no easy way to tell whether a "trending" stock has real evidence behind it. Signal Desk, built for the "Signal in the noise" problem statement, is an AI research desk that gives them a cited, calibrated and manipulation-resistant view, in plain language and in their own language. It is educational only, with paper trades and no investment advice.

### Approach

- **Data:** NSE prices, the NIFTY 50 index, sector and P/E from yfinance, plus company news from Google News RSS (India edition) and Yahoo, relevance-filtered and deduplicated. Prices and metrics are computed by code, never by the model.
- **Manipulation shield:** a deterministic layer runs before any model reads external text. Hidden instructions are blocked, hype and coordinated posts are excluded, and high-impact claims (such as a fraud allegation) need a trusted or independent second source.
- **Dual-LLM isolation:** only an isolated Gemini reader sees raw news text, fenced and with the task restated after it. It returns facts with verbatim quotes, and code checks that every quote exists in its source.
- **Enforced citations:** a researcher agent writes claims that cite fact IDs. A claim is shown only if the cited facts exist and every number in it appears in the cited passage. Rejected claims are counted in the UI.
- **Debate:** bull, bear and skeptic agents open independently, rebut once, and two independent judges rule. Their disagreement is shown as uncertainty.
- **Forecast:** one fixed question, "will the stock beat the NIFTY 50 over the next 20 trading days?". The anchor comes from a 10-year walk-forward backtest (776 out-of-sample forecasts, Brier score). The judges can move it by at most 10 points, then the move is halved. Forecasts go to a CSV ledger for later scoring.
- **Risk and explanation:** a risk-parity paper portfolio with position, sector and drawdown limits, beta and RBI rate stress tests and VaR/CVaR; a code-built plain-language summary, a glossary, read-aloud voice (Gnani Timbre TTS with a browser fallback) and English, Hindi, Tamil and Portuguese.
- **Live demo:** judges can add a feed item or a market shock preset and re-run the analysis, or open the 13-attack self-test tab. Full analyses are saved as JSON snapshots so the demo works within the Gemini free tier.

### Tech stack

Python, Streamlit (Community Cloud), Google Gemini via google-genai, yfinance, feedparser, pandas, pydantic, scikit-learn, pytest, ruff, mypy, GitHub Actions, uv.

## My contribution

I built Signal Desk alone, end to end. I chose the persona and the fixed 20-day "beat the NIFTY 50" question so the forecast could be backtested and scored. I designed the pipeline: code-computed metrics, the deterministic manipulation shield, the Dual-LLM reader, the code-enforced citation and number check, the bull, bear and skeptic debate with two judges, and the anchored forecast with a capped AI adjustment. I ran the 10-year backtest and kept a 50% anchor when no model beat the coin flip. I also built the risk-managed paper portfolio, the multilingual explainer and voice, the live feed and the attack self-test, wrote the offline test suite with CI quality gates, and deployed the app on Streamlit Community Cloud. I used Claude Code as a coding assistant, as disclosed in the repository.

## What I learned

The most useful result was a negative one: over 776 out-of-sample forecasts, neither the base rate nor a logistic model on price signals beat a 50% coin flip, so being honest about uncertainty mattered more than a clever model. Enforcing citations and blocking injected text in code, instead of trusting prompts, made the system much harder to fool. The Gemini free tier limits pushed me to save snapshots and re-run incrementally. Next, I would score the forecast ledger against real outcomes and widen the stock list beyond 8 large caps.
