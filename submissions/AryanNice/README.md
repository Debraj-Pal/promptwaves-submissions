# SignalDeskAI

## Participant

- **Name:** Aryan Nice
- **GitHub:** @AryanNice
- **Team:** Laura
- **Teammates:** @G4TON (Gopathi)

## Project

- **Repository:** https://github.com/G4TON/signaldesk
- **Demo / video:** https://youtu.be/CzLofeMuH1M

### Problem

First-time Indian retail investors face noisy market commentary, syndicated rumors repeated as independent facts, and AI assistants that hallucinate stock forecasts or fall for prompt injections. Meanwhile, basic paper-trading apps mislead beginners by ignoring Indian statutory brokerage, STT, GST, stamp duty, slippage, and market hours. SignalDeskAI gives beginners an understandable NSE/BSE research and paper-trading desk that verifies news across independent sources and explains risk-bounded signals in plain English and Hindi.

### Approach

SignalDeskAI isolates evidence verification, multi-agent synthesis, and deterministic financial math into separate guardrailed layers. Market snapshots and live news are fetched via `yfinance`, NSE quote cross-checks, and Google News India RSS restricted by SSRF domain allowlisting and Unicode NFKC prompt-injection sanitization. Verified baseline claims (`VERIFIED`, `CLEAN`, non-disputed) stay isolated from hypothetical user scenarios, and contradicted claims require two-stage backend confirmation before hypothetical use. A 4-agent debate (`BULL`, `BEAR`, `RISK`, `JUDGE`) using Gemini (`gemini-3-flash-preview`) summarizes cited claim IDs while deterministic Python formulas compute forecast bounds and Indian paper-trade costs.

### Tech stack

Python, FastAPI, SQLAlchemy, Alembic, SQLite, Pydantic v2, Google Gemini API (`gemini-3-flash-preview`), yfinance, React 19, TypeScript, Vite, Driver.js, Web Speech API

## My contribution

I originated the core SignalDeskAI product idea and built the complete React and TypeScript frontend for first-time Indian investors. I implemented full English and Hindi localization across every dashboard tab and voice guide, designed the pitch-black liquid-glass and light-mode interface with vertical sidebar navigation, and resolved numerous UI and integration bugs. I also strengthened security and code quality by tightening SSRF, XSS, and prompt-injection defenses, isolating baseline truth from scenario simulations, and debugging Vercel deployment issues.

## What I learned

Building SignalDeskAI taught me how Indian stock markets work—from delivery taxes and slippage to circuit limits and why deterministic math must remain separate from LLM text. Working in Antigravity taught me how custom workspace skills, modular refactoring, and automated tests speed up quality engineering. Early Vercel deployment errors failed due to entrypoint and static-routing mismatches, which taught me how ASGI and Vite deployments work together; next, I would add managed PostgreSQL persistence and real-time market streaming.
