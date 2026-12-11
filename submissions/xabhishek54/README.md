# VERITAS – Evidence-First AI Equity Research Desk


## Participant

- **Name:** Abhishek Karn
- **GitHub:** [@xabhishek54](https://github.com/xabhishek54)
- **Team:** Solo
- **Teammates:** None

## Project

- **Repository:** https://github.com/xabhishek54/veritas
- **Demo / video:** https://www.youtube.com/watch?v=Jgt2riLlYcs

### Problem

AI assistants used for equity research face four major reliability challenges: look-ahead data leakage, fabricated figures and unsupported citations, vulnerability to rumours and prompt injection, and unconstrained portfolio decisions. In an anonymised market with noisy information feeds and strict research cutoffs, a conventional single-prompt LLM cannot reliably establish which information was available at a given time or distinguish verified disclosures from manipulation. VERITAS addresses these challenges through an auditable, evidence-first AI research desk that produces traceable probabilistic forecasts and risk-constrained paper portfolios.

### Approach

VERITAS combines deterministic financial analytics with multi-agent reasoning through a modular pipeline built using **FastAPI, PostgreSQL 17, and LangGraph**.

- **Data ingestion and temporal isolation:** Designed a flexible ingestion layer for Indian equity research, supporting structured market data, financial statements, corporate announcements, regulatory filings, and macroeconomic releases. The architecture accommodates primary information sources such as NSE/BSE corporate disclosures, SEBI filings, and RBI publications. A central `DataAccessPolicy` enforces `available_at <= cutoff_at`, preventing information published after the research cutoff from reaching agents. Development and reproducible evaluation use an anonymised synthetic 50-company dataset, with post-cutoff outcomes isolated from the research pipeline.
- **Deterministic analytics and evidence security:** Calculates technical indicators and fundamental ratios in Python before agent execution. Source documents are split into SHA-256-hashed passages, ranked across six trust tiers, and supplied to agents through versioned prompts with explicit untrusted-source boundaries. Additional checks detect embedded instructions and duplicate rumour clusters.
- **Multi-agent research and synthesis:** A LangGraph workflow coordinates Fundamental, Technical, and News/Macro analysts, followed by deterministic evidence validation, Red-Team checks, Bull vs. Bear debate, and Judge synthesis. The system generates immutable probabilistic forecasts, evaluates them using Brier scores against a walk-forward scikit-learn baseline, and constructs a constrained inverse-volatility paper portfolio. It supports deterministic offline execution through `MockProvider` and an OpenAI-compatible LLM provider adapter.

### Tech stack

- **Languages:** Python 3.12, TypeScript
- **Backend & Database:** FastAPI, PostgreSQL, SQLAlchemy, Pydantic
- **AI & Agent Orchestration:** LangGraph, OpenAI-compatible LLMs
- **Data & Analytics:** NumPy, Pandas, SciPy, scikit-learn
- **Frontend:** React, Vite, Tailwind CSS, Recharts
- **Testing & Code Quality:** pytest, Vitest, Ruff

## My contribution

I independently designed and developed VERITAS end-to-end, taking ownership of its architecture, backend, agent orchestration, security, forecasting, and frontend.

- **Data engineering:** Built dataset inspection, row validation and quarantine, synthetic data generation, SHA-256 passage chunking, and `DataAccessPolicy` to prevent temporal leakage, including delayed disclosures whose publication dates fell after the cutoff.
- **Agent orchestration and security:** Authored seven versioned prompts for the Fundamental, Technical, News/Macro, Red-Team, Bull, Bear, and Judge agents. Implemented the deterministic Claim Verifier, source-trust checks, prompt-injection detection, duplicate-rumour guards, and LangGraph research workflow.
- **Forecasting and risk management:** Implemented immutable versioned forecast commitments, Brier score evaluation, an inverse-volatility paper portfolio allocator with independent constraint validation, and the Market Shock Lab with custom feed injection and JSON/CSV exports.
- **Frontend and testing:** Developed all seven React views: Dashboard, Company Research, Evidence Explorer, Forecasts, Paper Portfolio, Market Shock Lab, and Evaluation. Built automated backend and frontend test suites and accessibility checks.

## What I learned

I learned that reliable multi-agent systems require more than connecting multiple LLMs. Separating deterministic calculations and claim verification from generated reasoning made the system more reliable and allowed hallucination and prompt-injection checks to be tested systematically. I also discovered that temporal leakage and rumour detection require careful source validation and corroboration rather than simplistic filtering rules. Our forecasts achieved a Brier score of approximately **0.265**, compared with a **0.25 equal-weight baseline**, highlighting the need for better probability calibration. My next steps would be integrating the organiser's actual dataset, evaluating forecasts over longer historical windows, and benchmarking multiple LLM providers.
