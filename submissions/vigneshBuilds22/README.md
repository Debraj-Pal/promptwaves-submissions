# Veritas NSE

## Participant
- **Name:** Vignesh Anburose
- **GitHub:** @vigneshBuilds22
- **Team:** Solo
- **Teammates:** None

## Project
- **Repository:** https://github.com/vigneshBuilds22/veritas-nse
- **Demo / video:** https://drive.google.com/file/d/1VKvwH-3DCRRmfS8Aeze1_RJDhQhTU3n-/view?usp=drive_link

### Problem
Autonomous financial research agents frequently fail when exposed to noisy or adversarial market feeds—falling for hidden prompt injections, hallucinating source citations, or inventing unjustified position sizes. Veritas NSE solves this by building an adversarial-resistant NSE equity research and portfolio risk desk where LLM reasoning is strictly separated from deterministic verification and quantitative risk math.

### Approach
Veritas NSE processes market signals through a five-stage pipeline (`Ingest -> Sanitize -> Debate -> Verify -> Size`). Incoming items and custom user-injected shocks first pass through a deterministic sanitizer (`sanitizer.py`) that strips visible and zero-width Unicode prompt injections, blocks spoofed domains, and quarantines unverified rumors with zero probability shift. Multi-agent synthesis (Bull, Bear, Skeptic, and Judge synthesis using hosted LLMs with automatic deterministic fallback) runs over live `yfinance` equity prices and structured signals, after which `verifier.py` redacts any unverified citation IDs. Finally, `bayesian.py` and `portfolio.py` execute pure-Python Bayesian probability updates, quarter-Kelly position sizing, concentration caps, and drawdown guardrails.

### Tech stack
Python, Streamlit, yfinance, Anthropic Claude API, Google Gemini API, Pytest

## My contribution
I designed, built, tested, and deployed the entire Veritas NSE system solo. Specifically, I implemented the deterministic prompt-injection sanitizer, zero-width character filter, spoofed-domain blocker, and rumor quarantine engine (`sanitizer.py`); built the post-LLM citation redaction layer (`verifier.py`); wrote the pure-Python Bayesian updating and quarter-Kelly portfolio sizing engine (`bayesian.py`, `portfolio.py`); developed the interactive Streamlit research desk with custom shock testing, telemetry strip, and hosted LLM / deterministic fallback modes (`app.py`); and wrote the 21-test `pytest` suite.

## What I learned
Keeping safety and math guardrails outside the LLM prompt—via deterministic pre-sanitization, post-generation citation redaction, and pure-Python Bayesian/Kelly formulas—makes behavior auditable and eliminates silent numerical drift. Building a live custom shock injector and zero-setup fallback mode also proved critical so evaluators can stress-test adversarial inputs directly in the browser without local setup friction.
