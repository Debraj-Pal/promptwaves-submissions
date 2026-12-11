# VeriDesk AI 2.0 — The Zero-Trust Epistemic Market Courtroom

## Participant
- **Name:** A Mohamed Yusuff
- **GitHub:** @Mohamed-529
- **Team:** Solo
- **Teammates:** None

## Project
- **Repository:** https://github.com/Mohamed-529/Veridesk-2.O
- **Demo / video:** https://veridesk-2-o.vercel.app/ | Video: https://github.com/Mohamed-529/Veridesk-2.O/blob/main/video/out/veridex_final.mp4

### Problem
Millions of first-time retail investors in India make equity decisions based on unverified social media tips, rumours, and sensational headlines, while institutional desks rely on audited filings and structured risk controls. Standard AI chatbots can summarize market news, but they hallucinate citations and are easily fooled by poisoned feeds or prompt injections. VeriDesk AI 2.0 solves this by building an autonomous research desk that is sourced, calibrated, and resistant to manipulation.

### Approach
VeriDesk AI 2.0 routes every company query through a Zero-Trust Security Firewall (NFKC Unicode normalization, prompt-injection detection, and SHA-256 hash-chained audit logging) before any data reaches the reasoning agents. Three parallel agents—Bull, Bear, and Forensic Skeptic—debate verified passages and cross-rebut each other using Google Gemini (`gemini-2.5-flash`) / Groq (`llama-3.3-70b-versatile`) with a deterministic fallback, while a Judge agent outputs a calibrated 4-week outperformance probability with exact `[DOC_ID:PASSAGE]` Glassbox citations and 5 Indian language translations + voice readout. Live market telemetry is pulled from Yahoo Finance (NSE `.NS` and global equity chart/search APIs) and Google News India RSS, while Python/NumPy deterministically enforces a 10% single-stock cap, 25% sector cap, and -8% max drawdown guardrail alongside rolling Brier Score calibration.

### Tech stack
Python, FastAPI, Pydantic v2, NumPy, SQLite (WAL), Google Gemini API (`gemini-2.5-flash`), Groq API (`llama-3.3-70b-versatile`), React, TypeScript, Tailwind CSS, Framer Motion, Vite, Vitest, Pytest, Remotion, Vercel, Render

## My contribution
As a solo participant, I designed and built the entire end-to-end VeriDesk AI 2.0 system, including the FastAPI backend, the NFKC/SHA-256 Zero-Trust Security Firewall, the 3-agent adversarial courtroom with citation verification, the live NSE/global Yahoo Finance and Google News RSS ingestion pipeline, the deterministic NumPy risk and Brier calibration engines, and the React + TypeScript editorial frontend with multi-language voice readout (`English`, `தமிழ்`, `हिन्दी`, `ಕನ್ನಡ`, `తెలుగు`) and Forensic Evidence Vault. I also wrote 24 backend Pytest tests, frontend Vitest tests, deployed the backend on Render and frontend on Vercel, and produced the 3-minute Remotion demo video.

## What I learned
Separating LLM reasoning from deterministic Python/NumPy risk and calibration logic was key—LLMs are strong at synthesizing conflicting filings, but financial guardrails and probability scoring must remain strictly deterministic. I also learned how easily naive RAG pipelines can be hijacked by hidden prompt injections in news feeds, which motivated the hash-chained Quarantine Vault, and how important localized Indian-language summaries and fast caching are for retail accessibility. Next, I would add direct SEBI/NSE filing PDF parsing and user portfolio backtesting over longer multi-year horizons.
