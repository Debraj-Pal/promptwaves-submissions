# SignalDesk

## Participant
- **Name:** Swapnil Sunil Bhabal
- **GitHub:** @Swapnilbhabal
- **Team:** GradientDescent
- **Teammates:** @AdeshSrivastava-06, @nandvilkararyan, @Daksh171

## Project
- **Repository:** https://github.com/AdeshSrivastava-06/PromptWaves
- **Demo / video:** [Live App](https://promptwaves-nse-research-desk.onrender.com) | [Demo Video](https://youtu.be/_WXvWk-kPus)

### Problem
First-time retail investors in India often rely on social media tips, unverified headlines, and hype-driven narratives when researching NSE stocks. Existing AI tools either hallucinate numbers without citing sources, fall for prompt injections or coordinated rumours, or give opaque buy or sell advice with no risk guardrails. Retail investors need a transparent, manipulation-resistant research assistant that uses only real market data, verifies every claim against primary documents, quantifies uncertainty honestly, and explains risks in simple language.

### Approach
We built SignalDesk, an autonomous multi-agent AI research desk for 12 liquid Nifty 50 stocks across 6 sectors, benchmarked against the Nifty 50. Instead of letting an AI guess freely, our pipeline separates facts, safety, math, and explanation:
1. Real and Live Data Ingestion: Fetches daily prices and fundamentals from Yahoo Finance, NSE and BSE corporate filings, financial news RSS feeds, and RBI and SEBI macro releases into SQLite with snapshot fallback and freshness checks.
2. Five-Layer Manipulation Resistance: Filters every document and live user feed item through source trust scoring, hype and pump rule checks, prompt-injection scanning, AI content classification, and shock corroboration, quarantining suspicious items before they reach any agent.
3. Time-Travel Retrieval and Plain-Python Verification: Indexes trusted passages locally in ChromaDB using BAAI/bge-small-en-v1.5 embeddings through fastembed and enforces a deterministic Python verifier that checks every agent quote and number against the source document, dropping any unsupported claim.
4. Calibrated Forecasting and Debate: Combines a walk-forward logistic regression quantitative baseline with a three-agent debate (Bull, Bear, and Risk) and a Judge agent whose probability adjustment is strictly bounded to plus or minus 10 percentage points.
5. Risk-Managed Paper Portfolio and Accessible UI: Sizes a paper portfolio within strict stock (20%) and sector (40%) limits with market and sector stress tests, presented in a clean, mobile-responsive React terminal with plain-language English and Hindi summaries, voice playback, and educational disclaimers.

### Tech stack
- **Backend and API:** Python 3.11+, FastAPI, Uvicorn, Pydantic, SQLite
- **AI and Retrieval:** Groq (openai/gpt-oss-20b, llama-3.3-70b-versatile) with Gemini automatic fallback, fastembed (BAAI/bge-small-en-v1.5 ONNX), ChromaDB
- **Quantitative and Risk Engine:** pandas, NumPy, scikit-learn
- **Data Sources:** yfinance, NSE and BSE filings (pypdf, pdfplumber), financial news RSS, RBI and SEBI macro feeds
- **Frontend:** React 19, Vite, Recharts, Web Speech API, ESLint with jsx-a11y, axe-core
- **Testing:** Pytest, Ruff, Mypy
- **Deployment:** Docker, Render, Google Cloud Run

## My contribution
I focused on the real-data ingestion pipeline and the deterministic citation verifier, pairing with Adesh to test the fetchers and review the generated Python modules. While yfinance, NSE Corporate Announcements (39 filings), and financial news RSS worked, Reddit RSS returned zero items and the macro fetcher hit a warning. I verified the SQLite snapshot fallback and checked the exact quote and number matching logic in core/verifier.py.

## What I learned
Public financial feeds fail unevenly, so a working fallback snapshot matters more than chasing every possible source. Exact string and number verification in plain Python also proved far more reliable than asking another model to check its own citations. Having strict source timestamps and honest empty states kept us from presenting stale or missing feeds as live data.

Data Sources: yfinance, NSE and BSE filings (pypdf, pdfplumber), financial news RSS, RBI and SEBI macro feeds
Frontend: React 19, Vite, Recharts, Web Speech API, ESLint with jsx-a11y, axe-core
Testing and Deployment: Pytest, Ruff, Mypy, Docker, Render, Google Cloud Run
