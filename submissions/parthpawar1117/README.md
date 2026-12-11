# Signal Desk

## Participant

- **Name:** Parth Pawar
- **GitHub:** @parthpawar1117
- **Team:** Without-You
- **Teammates:** None

## Project

- **Repository:** https://github.com/parthpawar1117/promptwaves-signal-desk
- **Demo / video:** https://drive.google.com/drive/folders/1x3eqhI47A5sGTGIClYgxe1a4FKOgE4Ys?usp=sharing (the live Streamlit app is linked at the top of the repository README)

### Problem

Retail investors in India get flooded with stock "tips": Telegram forwards, rumours and PDFs that look like broker research. SEBI found that 93% of individual F&O traders lost money between FY22 and FY24. An AI research assistant can make this worse, because it summarises a fake rumour or a hidden prompt injection as confidently as it summarises real news. We wanted an AI research desk for Indian stocks that is hard to fool.

### Approach

The rule is **AI proposes, code decides**. Each run goes through a fixed pipeline:

1. **Ingest:** prices from Yahoo Finance (yfinance, end-of-day/delayed), headlines from Google News RSS, and items that a judge adds to the live feed.
2. **Security scan:** a sanitizer strips prompt-injection text (hidden HTML, "ignore previous instructions", override phrases) before any model sees it. Each source gets a credibility tier. A single low-tier item that no credible outlet corroborates is quarantined.
3. **Agent debate (Gemini 3.5 Flash-Lite):** a Bull agent builds the case, a deterministic verifier checks it, the Bear rebuts only the verified Bull claims, a Skeptic challenges weak sources, and the Judge sees verified claims only.
4. **Citation verifier (plain code, not an LLM):** every claim must quote a passage from its source (exact or ≥92% fuzzy match). Every number in the quote must exist in the source, and every number in the claim must appear in the quote. Claims that fail are blocked.
5. **Bounded forecast:** the forecast is the probability of beating the Nifty 50 over 4 weeks. It starts from a historical base rate and verified evidence moves it through a tanh squash (±12 pp from evidence, ±15 pp total cap), so no single document can swing it.
6. **Explain:** a plain-language summary in English or Hindi, a paper portfolio with hard risk limits, and a Market Shock Lab where judges inject a real shock, a fake rumour, a poisoned PDF or a fabricated claim and watch the analysis rerun.

If Gemini fails, a circuit breaker separates transient errors (429/5xx) from permanent ones (401/404). The desk then falls back to rule-based agents instead of crashing.

### Tech stack

Python 3.12, Streamlit (deployed on Streamlit Community Cloud), Google Gemini via the `google-genai` SDK, yfinance, Google News RSS, pandas, NumPy, Plotly, RapidFuzz (fuzzy quote matching), feedparser, pytest (59 tests).

## My contribution

I designed and built Signal Desk end to end:

- the "AI proposes, code decides" architecture
- the four-agent debate (Bull, Bear, Skeptic, Judge) and their Gemini prompts
- the deterministic citation verifier, including a fix so that period phrases like "20-day" stop causing false blocks while fabricated numbers are still caught
- the prompt-injection sanitizer and source-tier quarantine
- the bounded forecast and risk engine
- the transient-vs-permanent LLM circuit breaker
- the Market Shock Lab and the Streamlit UI with Hindi explanations

I wrote the test suite (59 tests) and a reproducible evidence script. In our tests, 14 of 14 fabricated claims were blocked, and a poisoned document moved the forecast by +0.0 pp. I ran controlled clean/poisoned/sanitized experiments against real Gemini, deployed the app and recorded the demo. I used AI coding assistants during development, and this is disclosed in the project README.

## What I learned

The model was not the hardest part. Deciding what it is allowed to influence was. Letting plain code, not the LLM, have the final say on citations and on how far the forecast can move made the system much harder to manipulate. What didn't work was the forecast itself: it beat a coin flip on only 6 of 14 stocks (Brier 0.267 vs 0.25), so the honest next step is a larger backtest and better base rates before adding any more agents.
