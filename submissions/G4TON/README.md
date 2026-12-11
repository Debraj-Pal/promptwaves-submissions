# SignalDeskAI
## Participant

- **Name:** Gopathi Krishna U Nair
- **GitHub:** @G4TON
- **Team:** Laura
- **Teammates:** @AryanNice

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

I built the core FastAPI backend architecture, SQLAlchemy and Alembic data models, one-click opportunity scanner, deterministic forecast engine, and paper-trading execution and analytics pipeline. I debugged and strengthened how AI news sources, multi-domain corroboration, and volatility-scaled forecasts work together, fixing key bugs in source verification and forecast reliability. I also set up the interactive multi-page Driver.js product tour in English and Hindi so beginners can walk through every tab hands-on.

## What I learned

Building SignalDeskAI proved how essential strict source corroboration, canonical signal state transitions, and deterministic validation are in financial AI systems. Debugging AI sources and forecast uncertainty showed me why every number should trace back to verified timestamps instead of unverified market chatter. Next, I would add automated historical backtesting across a broader NSE/BSE universe and live broker-grade market feeds.
