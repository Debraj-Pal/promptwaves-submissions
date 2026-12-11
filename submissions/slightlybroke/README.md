# Tattva
<p align="left"><strong>Find the truth beneath the trade.</strong></p>

<p align="center">
  <img src="https://raw.githubusercontent.com/slightlybroke/tattva/main/frontend/assets/og-preview.png" alt="Tattva | Find the truth beneath the trade" width="100%">
</p>

## Participant
- **Name:** Shubham Ranswal
- **GitHub:** [@slightlybroke](https://github.com/slightlybroke)
- **Team:** Solo
- **Teammates:** None

## Project
- **Repository:** https://github.com/slightlybroke/tattva
- **Demo / video:** https://youtu.be/os9vBrO0dBQ
- **Live application:** https://try-tattva.onrender.com/
- **Devfolio:** https://devfolio.co/projects/tattva-f5b7

### Problem

First-time Indian retail investors often struggle to distinguish credible financial evidence from speculative tips, unverified news and misleading AI-generated research. General-purpose AI assistants can invent citations, overstate forecast certainty or follow adversarial instructions embedded in market content. Tattva addresses the PromptWaves **Signal in the Noise** challenge with an autonomous, evidence-first equity research desk that makes research more transparent, manipulation-resistant and accountable, without risking real money.

### Approach

Tattva separates **verification from reasoning**. Deterministic Python components control statistical forecasts, evidence screening and portfolio constraints; optional Google Gemini reasoning operates on admitted, citation-linked evidence.

| Stage | Implementation |
| --- | --- |
| Guided research | English/Hindi text and voice-assisted input extracts the equity symbol, horizon, capital and risk tolerance, asking for missing details. |
| Evidence ingestion | Fetches market observations and official disclosures, extracts page-level passages from uploaded PDFs and records source provenance. |
| Security firewall | Screens unverified allegations, source impersonation and obfuscated prompt injection; quarantined inputs cannot shift the numerical forecast. Outbound requests use SSRF defenses and connect-time DNS pinning. |
| Research council | Concurrent Bull, Bear and Quant analysts, structured cross-examination and Judge synthesis. Optional Gemini BYOK prompts constrain reasoning to admitted evidence IDs; Pydantic schemas and citation checks validate output, with explicit deterministic fallback. |
| Forecasting | Historical Beta(2,2) estimates of NIFTY 50 outperformance over 5, 20 or 60 trading sessions, with credible intervals, walk-forward validation and Brier score comparison against a 0.25 baseline. |
| Market Shock & risk | Distinguishes rejected manipulation from hypothetical economic scenarios. Paper portfolios enforce 5/10/15% position limits by risk profile, a 25% sector cap, at least 15% cash and a halt at 10% drawdown. |
| Accountability | Chronological price-only replay with transaction costs, browser-local forecast journal, outcome evaluation and downloadable PDF dossiers with source references. |

**Live data sources:** Yahoo Finance (`yfinance`) for adjusted daily NSE equity prices and the NIFTY 50 benchmark (`^NSEI`); NSE corporate announcements; RBI press-release RSS; Google News RSS for secondary context only; and user-uploaded financial PDFs. Live mode fails closed on insufficient market history rather than silently substituting synthetic observations. The optional synthetic mode is explicitly labelled.

**Verification:** The documented release results report 47 passing non-live tests, approximately 90% backend statement coverage, passing Ruff and Mypy checks, Chromium end-to-end tests and a non-root Docker runtime. Live market integration was tested across RELIANCE, TCS, HDFCBANK and SUNPHARMA, including 23/23 application-validated HDFCBANK citations. The recorded demo uses the deterministic engine; the automated live Gemini API probe is documented as not verified.

<p align="center">
  <img src="https://raw.githubusercontent.com/slightlybroke/tattva/main/docs/screenshots/02-overview.png" alt="Tattva research overview with probabilistic forecasts and uncertainty" width="48%">
  <img src="https://raw.githubusercontent.com/slightlybroke/tattva/main/docs/screenshots/05-market-shock.png" alt="Tattva Market Shock Arena demonstrating quarantine and scenario evaluation" width="48%">
</p>

[Full visual walkthrough](https://github.com/slightlybroke/tattva#visual-walkthrough) · [Full project documentation](https://github.com/slightlybroke/tattva) · [Architecture](https://github.com/slightlybroke/tattva/blob/main/docs/ARCHITECTURE.md) · [Security](https://github.com/slightlybroke/tattva/blob/main/SECURITY.md) · [CI workflow](https://github.com/slightlybroke/tattva/actions/workflows/ci.yml)

### Tech stack

Python 3.10+, FastAPI, Pydantic v2, Google Gemini (optional session-only BYOK), vanilla JavaScript ES modules, HTML5, CSS3, IndexedDB, Web Speech API, yfinance, pypdf, ReportLab, Pytest, Playwright, Ruff, Mypy, GitHub Actions, Docker and Render.

## My contribution

As the solo participant, I owned the product direction, architecture decisions, implementation review, integration, testing and deployment of Tattva. I designed the separation between deterministic verification and optional LLM reasoning, refined the multi-agent research workflow and defined the evidence, uncertainty and risk safeguards. I also drove the responsive workspace design, browser-local persistence, PDF reporting, evaluation workflows, production deployment and final demonstration. I iteratively tested and debugged the application and made the decision to demonstrate the deterministic engine with real market data rather than claim successful Gemini execution when the live council could not be reliably validated.

I used Google Antigravity (Gemini) for AI-assisted implementation, security hardening, UI engineering and testing and ChatGPT for initial prototyping, planning and troubleshooting. The original repository documents the runtime model configuration and AI-assisted development disclosures.

## What I learned

The most important lesson was that a convincing financial answer is not necessarily a trustworthy one: citation validation and deterministic boundaries are essential. Separating the forecasting and risk engines from LLM reasoning made the product useful even when Gemini was unavailable or its output failed validation. I also learned to distinguish historical forecast evaluation from proof of future performance. Next, I would expand independent forecast evaluation, improve live Gemini reliability and broaden coverage beyond the current eight-stock NSE research universe.

---

Tattva is an educational paper sandbox, not personalized investment advice. It does not connect to brokerages or execute real trades; historical replay is price-only, and the local forecast journal is not an independently timestamped or cryptographically authenticated record. Data availability and usage remain subject to upstream providers' terms.

**Evidence over hype. Research before risk.**
