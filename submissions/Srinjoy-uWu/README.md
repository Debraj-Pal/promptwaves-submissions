# SIGNAL DESK

## Participant
- **Name:** Srinjoy Das
- **GitHub:** @Srinjoy-uWu
- **Team:** Solo
- **Teammates:** None

## Project
- **Repository:** https://github.com/Srinjoy-uWu/signal-desk
- **Demo / video:** https://youtu.be/eEpjgA-BzoI?si=7PAwGqr02O3OTDWF

### Problem
Millions of retail investors in India rely on social media tips, hype, and unverified headlines, while generic AI assistants hallucinate financial figures, omit verifiable sources, and are easily steered by planted rumours or hidden prompt injections. SIGNAL DESK solves this by providing an autonomous, citation-verified Indian equity research terminal that separates deterministic Python math from multi-agent LLM reasoning.

### Approach
SIGNAL DESK pulls live Indian market data via `yfinance` (15 NSE leaders and 5 Indian indices) alongside sanitized live news, and runs a parallel multi-agent debate (Bull, Bear, and Quant analysts) synthesized by a Judge agent. The LLM layer defaults to Google Gemini (with runtime key-adaptive model discovery and 30-minute `evidence_hash` caching) and, as of the latest commit, includes a universal multi-provider adapter supporting API keys from OpenAI, Anthropic (Claude), Groq, OpenRouter, DeepSeek, xAI, Mistral, Together, and custom/local OpenAI-compatible endpoints (such as Ollama). Every factual claim maps to a clickable sentence-level citation (`EV-<id>#s<n>`) verified by a mechanical Python guardrail (`citations.py`) that flags unsupported or direction-mismatched claims. Python exclusively owns all 20-trading-session beat-NIFTY probability forecasts (with Brier scores) and risk-managed paper portfolio rules (35% Financials sector cap and stress-loss cash scaling), while Shock Lab lets judges inject live text, allowlisted `rbi.org.in`/`nseindia.com` URLs, or offline PDFs through an EN/HI/Hinglish prompt-injection sanitizer with Base vs. `IF TRUE` scenario isolation.

### Tech stack
Python, FastAPI, React, TypeScript, Vite, Google Gemini API (plus universal OpenAI/Anthropic/Groq/OpenRouter/custom LLM adapter), yfinance, pypdf, Render

## My contribution
As a solo participant, I architected, built, tested, and deployed the entire SIGNAL DESK stack end-to-end. On the backend, I engineered the `yfinance` market data pipeline, the parallel Bull/Bear/Quant/Judge orchestration with concurrency caps and hash caching, the universal multi-provider LLM adapter with key-prefix auto-detection, the deterministic Python forecasting and paper-portfolio risk engine, the mechanical citation verifier (`citations.py`), and the Shock Lab ingestion pipeline with EN/HI/Hinglish prompt-injection sanitization and SSRF protection—verified by automated `pytest` suites. On the frontend, I built the React/TypeScript terminal UI featuring inline SVG sparklines, a sector allocation donut chart, clickable citation provenance, a full-debate English/Hindi toggle, and a persistent Dark Obsidian / Institutional Light theme switcher.

## What I learned
Separating deterministic Python math and mechanical citation verification from LLM reasoning proved essential—even well-prompted models occasionally drift on evidence IDs, so catching and surfacing `Unverified` claims transparently is far safer than trusting prompt instructions alone. I also learned how to design around real-world free-tier API constraints (like Gemini `503` spikes and cloud IP blocks on unofficial filing scrapers) using caching, graceful failover, multi-provider key compatibility, and honest feed disclosures. Next, I plan to add automated end-to-end evaluation benchmarks and real-time exchange filing integrations.
