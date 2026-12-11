# SignalDesk
## Participant
- **Name:** Vyshali N S
- **GitHub:** https://github.com/vyshalins
- **Team:** BoredMass
- **Teammates:** @chinmayibt02
## Project
- **Repository:** https://github.com/chinmayibt02/signaldesk
- **Demo / video:** https://canva.link/dumagv0s1mhufm9 / https://signaldesk-7as8.vercel.app/
### Problem
Indian retail investors piece together decisions from news, social media, and single AI answers that often invent facts or skip risks. Fragmented sources make it hard to separate evidence from speculation. Signal Desk turns company research into a multi-agent investigation with citations, adversarial review, and explainable output instead of one unchecked chatbot opinion.
### Approach
Five specialised agents (Fundamental, Quantitative, News/Macro, Bear, CRO) run through a fixed Python orchestrator on Groq. Claims are grounded with an evidence pipeline (ingest, chunk, BM25 retrieve, faithfulness and citation checks). Market inputs come from yfinance and optionally Upstox; a separate ML forecasting path and a deterministic paper portfolio sit beside the LLM layer. Results surface in a Streamlit research desk.
### Tech stack
Python, Streamlit, Groq API, Pandas, NumPy, scikit-learn, yfinance, optional Upstox API, BM25, Pydantic, SQLite/SQLAlchemy, Plotly, pytest
## My contribution
I owned the quantitative and market side of Signal Desk. I implemented market data providers and ingestion for yfinance and optional Upstox, including normalisation, storage, feature engineering, and validation so agents never invent prices or volumes. I built the scikit-learn forecasting engine—dataset construction, time-aware validation, calibrated outperformance probabilities, and attribution/explain helpers—and the deterministic paper-portfolio risk engine with sector and metrics logic so balances and limits cannot be overridden by the LLM. I also added the market-shock simulation lab used to stress-test portfolio behaviour under adversarial scenarios.
## What I learned
Keeping forecasts and portfolio math in pure Python/ML, outside Groq, was essential for credibility with judges and for auditability. Time-based train/validation/test splits mattered more than model complexity for avoiding leakage. Next I would harden live Upstox paths for production demos and add clearer forecast-calibration charts in the dashboard.
