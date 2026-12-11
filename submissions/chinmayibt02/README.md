# Signal Desk

## Participant
- **Name:** Chinmayi
- **GitHub:** @chinmayibt02
- **Team:** Boredmass
- **Teammates:** @vyshalins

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
I built the multi-agent research layer: agent roles and prompts, the Python orchestrator that runs Fundamental, Quant, News/Macro, Bear, and CRO in sequence, and the Groq LLM client with structured outputs. I also owned the evidence and trust stack—document ingestion, chunking, BM25 retrieval, claim and citation verification, rumour scoring, and prompt-injection hardening—plus the Streamlit desk UI and desk services that let a user pick a ticker, trigger a research run, and read each agent’s thesis with source-backed claims.

## What I learned
Separating agent reasoning from verified evidence made outputs far more trustworthy than a single free-form LLM answer. Prompt injection and fabricated citations were the hardest failure modes; treating retrieved documents as untrusted and validating every citation helped. Next I would improve disagreement surfacing between agents in the UI and tighten live retrieval latency for demo runs.
