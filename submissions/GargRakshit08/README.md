# EPIDOXA — Two-Ledger Equity Research & Fake-News Defense Engine

## Participant

- **Name:** Rakshit Garg
- **GitHub:** @GargRakshit08
- **Team:** Solo
- **Teammates:** None

## Project

- **Repository:** https://github.com/GargRakshit08/epidoxa
- **Demo / video:** [Live App Demo](https://gargrakshit08.github.io/epidoxa/) · [YouTube Video Walkthrough](https://youtu.be/GvAoAZlPDjk)

![EPIDOXA 36-Week Forecast Graph & 3 Debating AI Agents](assets/01_desktop_baseline.png)

### Problem

AI stock research assistants routinely mix up verified corporate facts with unverified market chatter, coordinated social media rumour storms, and adversarial prompt injections. Beginners also struggle to tell whether a stock forecast is backed by audited numbers or hype, and dense statistical jargon hides why a model took a stance or held back.

### Approach

EPIDOXA separates **Episteme (verified facts)** from **Doxa (crowd belief & perception)** inside a fail-closed research pipeline built for the 50-company anonymised NSE Time Machine universe (with zero external stock APIs per PromptWaves Rule 4.1):

1. **CaMeL Quarantine Firewall (`quarantine.py`):** Scans every incoming filing, news item, and social post inside a per-run `CANARY` isolation envelope to strip zero-width characters, homoglyphs, instruction overrides, forged roles, and scam promises before analysis.
2. **SHA-256 Span-Locked Custody (`custody.py`):** Binds every extracted quantitative metric to its source document hash and exact character span, failing closed on `MISMATCH` or `TAMPERED` edits.
3. **Echo-Cascade Collapse (`cascade.py`):** Uses 5-shingle Jaccard similarity, 64-bit BLAKE2b SimHash, and NetworkX connected components to collapse copy-pasted rumour bursts back to independent origins (`N_eff`) so rumours cannot shift fundamental valuations.
4. **Calibrated Forecasting & Conformal Abstention (`calibrator.py`):** Runs 5-fold chronological `TimeSeriesSplit` Logistic Regression with Platt calibration, sector-level RBI rate sensitivity, and conformal uncertainty gating (holding back at historical base rate with ₹0 allocated when risk or proof falls short).
5. **3 Debating Agents + Beginner Explainability (`debate.py`):** Pit Optimist Analyst, Skeptic Investigator, and Fake News Police against each other before a Judge synthesis renders the Minimum Flip Boundary alongside English, Hinglish, and हिन्दी audio briefs plus an interactive 36-week price and 4-week forecast graph.
6. **Risk-Constrained Portfolio (`portfolio.py`):** Allocates a ₹10,00,000 paper portfolio deterministically via SciPy `SLSQP` under a 12% single-stock cap, 30% sector cap, 20% minimum cash reserve, and a 12% drawdown circuit breaker.

### Tech stack

Python 3.13, FastAPI, Uvicorn, Scikit-learn, SciPy (`SLSQP`), NumPy, Pandas, NetworkX, SQLite FTS5 (`BM25`), Playwright Chromium, HTML/CSS/Vanilla JS SVG charts, optional Google GenAI SDK (`gemini-3.5-flash-lite`), GitHub Pages static bundle builder (`build_gh_pages.py`).

## My contribution

I designed and built EPIDOXA end-to-end as a solo participant. I architected the deterministic two-ledger separation so LLMs never compute probabilities or portfolio weights directly, implemented the CaMeL injection quarantine (`CANARY` leak detection), SHA-256 span custody verification with a live Tamper Probe modal, NetworkX echo-cascade collapse, walk-forward Platt calibration, conformal abstention gating, SciPy `SLSQP` portfolio optimization with drawdown stress testing, the 36-week price and 4-week projected forecast SVG chart, beginner-friendly English/Hinglish/हिन्दी voice summaries, an inspectable 12-company mixed real-vs-fake dataset uploader (`sample_upload_dataset/`) to verify zero hallucination on junk inputs, and 26 automated `pytest` plus Playwright browser verification checks.

## What I learned

Separating verifiable facts from market perception structurally at the pipeline boundary makes prompt-injection defense, rumour isolation, and citation faithfulness work together naturally instead of acting as fragile afterthoughts. I also learned that first-time investors need transparent step-by-step checks and clear price trajectory graphs—not statistical jargon—to trust why a research system accepted or rejected a headline.
