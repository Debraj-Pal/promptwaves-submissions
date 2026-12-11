# SignalDesk AI

## Participant
- **Name:** Vishal V
- **GitHub:** @vvishal0507
- **Team:** Solo
- **Teammates:** None

## Project
- **Repository:** https://github.com/vvishal0507/signaldesk-ai
- **Demo / video:** https://signaldesk-ai-tll9.onrender.com/

### Problem
Millions of Indian retail investors rely on unverified social media tips, Telegram forwards, and noisy headlines when evaluating NSE stocks. Generic AI assistants often hallucinate financial metrics, omit verifiable citations, and blindly obey hidden prompt injections embedded inside untrusted market feeds. SignalDesk AI solves this by delivering an autonomous, citation-verified, manipulation-resistant Indian equity research desk strictly within educational paper-trading guardrails.

### Approach
SignalDesk AI separates untrusted market ingestion from grounded multi-agent reasoning in a 5-stage pipeline. First, `app/data_provider.py` fetches live NSE quotes and 3-month annualized volatility via `yfinance` (`.NS` tickers) alongside real-time Google News India RSS feeds with a 120-second TTL cache. Second, `app/guardrails.py` runs a 2-stage hybrid defense before any agent sees the data—quarantining plain-text overrides, HTML comment injections, zero-width Unicode, NFKC homoglyphs, Base64-encoded payloads, multilingual hype, and uncorroborated rumours. Third, `app/agents.py` and `app/llm_client.py` orchestrate three specialist agents (Fundamental Bull, Skeptical Bear, Macro & Risk) powered by Google Gemini 2.5 Flash (with a deterministic grounded fallback) inside XML-delimited untrusted-data prompts, synthesized by a Judge Agent into a calibrated 4-week probability forecast against NIFTY 50. Fourth, a post-debate verifier enforces 100% verbatim passage citations, stripping any hallucinated document IDs. Finally, `app/portfolio.py` simulates a paper-only portfolio enforcing a 15% single-stock cap, 30% sector cap, 12% max drawdown cap, 95% 4-week parametric VaR, and 3 macro/sector stress tests, paired with a live Judge Market Shock Simulator (`POST /api/shock`) and plain-language English and Tamil explanations with Web Speech API voice narration.

### Tech stack
Python 3.11, FastAPI, Pydantic, Uvicorn, Google Gemini 2.5 Flash REST API, yfinance (NSE `.NS` live data), Google News India RSS, HTML5, CSS3, Vanilla JavaScript, Web Speech API, Docker, Render.

## My contribution
As a solo participant, I designed, built, tested, and deployed the entire SignalDesk AI system end-to-end. I architected the FastAPI backend (`app/main.py`), live NSE and RSS ingestion layer with TTL caching (`app/data_provider.py`), 2-stage prompt-injection and rumour quarantine engine (`app/guardrails.py`), 3-agent debate and Judge probability synthesis with strict verbatim citation verification (`app/agents.py`, `app/llm_client.py`), and the paper-portfolio risk engine with VaR and 3 stress scenarios (`app/portfolio.py`). I also built the accessible light-theme editorial frontend (`static/index.html`, `static/css/styles.css`, `static/js/app.js`) with strict Content-Security-Policy headers, bilingual English/Tamil voice explainability, a 16-test automated suite (`tests/test_pipeline.py`), and production deployment on Render.

## What I learned
Separating adversarial screening from LLM reasoning proved far more reliable than relying on system prompts alone—catching Base64, HTML-comment, and zero-width Unicode injections with zero forecast drift. Structuring Gemini outputs as strict JSON and resolving every cited `doc_id` back to verbatim source passages completely eliminated citation hallucinations. Next, I would add historical walk-forward Brier-score calibration tracking across NIFTY 500 stocks and direct NSE corporate filing PDF ingestion.
