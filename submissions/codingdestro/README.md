# Pramaan

## Participant

- **Name:** Mohd Anas
- **GitHub:** @codingdestro
- **Team:** Solo
- **Teammates:** None

## Project

- **Repository:** https://github.com/codingdestro/pramaan
- **Demo / video:** Not available

### Problem

Indian retail investors get stock tips from Telegram and forwarded notes, and most tools repeat rumours without showing a source. Pramaan is an evidence-first research deskthat reads filings, prices and news, cites every claim to a passage, and refuses to forecast when the evidence is thin.

### Approach

Pramaan timestamps and trust-tags each source, scans for hidden instructions, and extracts claims with character spans. A verifier checks entailment and numbers against the passage. Bull, bear and risk analysts argue from admitted evidence only, a judge writes the thesis with dissent, and a forecaster sets a probability against a stated base rate. A policy check blocks advice-like language, and a deterministic risk engine evaluates paper orders. The FastAPI service and Jinja/HTMX console expose the run, the evidence dialog, the live trace and the verdict. Live NSE, yfinance and news providers cover real symbols, while a snapshot path keeps the demo offline.

### Tech stack

Python 3.12, FastAPI, Pydantic, LangGraph, LangChain, Command Code model gateway,

yfinance, NSE MCP, RSS, SQLite, Jinja2, HTMX, pytest, ruff and mypy.

## My contribution

I built the evidence-first pipeline: trust-tiered ingestion, the injection firewall, claim extraction with spans, entailment and numeric verification, the bull/bear/risk panel, the judge and the base-rate forecast. I also built the FastAPI and CLI surfaces, the deterministic paper risk engine, and the teal Jinja/HTMX console with the live run trace, evidence dialog and stock universe. I added the yfinance market summary so real NSE symbols have dated text to research.

## What I learned

Numbers should come from parsers, not a language model, and verification must be a separate step so a confident writer cannot certify its own claim. The hard part was making the evidence path auditable and the UI honest about a slow run. Next I would add calibration on resolved forecasts, more primary filings, and a faster model tier for the verification pass.
