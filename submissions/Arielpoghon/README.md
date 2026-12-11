# SignalDesk

## Participant

- **Name:** Ariel Poghon
- **GitHub:** @Arielpoghon
- **Team:** Solo
- **Teammates:** None

## Project

- **Repository:** https://github.com/Arielpoghon/signal-desk
- **Demo / video:** https://signal-desk-bve5.onrender.com (live deployed app; judge mode is playable on the deployed URL)

### Problem

First-time investors drown in market noise: WhatsApp-style rumours, coordinated pump posts, and even prompt-injection payloads crafted to steer AI tools into bad calls. Ordinary LLM chatbots make this worse — they answer confidently, cite nothing, and are trivially manipulable. SignalDesk is a multi-agent research desk that filters the noise **before any model sees it**, then shows its work: every claim cites a document and quote, forecasts are calibrated probabilities instead of vibes, and manipulation is quarantined by guardrails rather than willpower.

### Approach

Five agents run a structured pipeline over a screened evidence feed: a fundamentals agent (filings, quarterly results), a news/sentiment agent, a deterministic quant layer (returns and volatility computed in code, never by the LLM), then separate bull and bear agents that argue the case from cited evidence only, and finally a judge agent that commits `P(beat index in 4 weeks)` clamped to [0.05, 0.95] into a sealed forecast ledger before outcomes are known. Guardrails wrap the whole pipeline: an injection shield screens feed items pre-LLM, a source-trust scorer downweights social vs wire sources, and a citation gate verifies every quote against the corpus (verbatim, fuzzy paraphrase, or rejected as fabrication). A risk-managed paper portfolio (12% position cap, 35% sector cap, 15% drawdown cap, −20% overnight stress) with a −20% stress budget that de-risks automatically, plus plain-English, Hindi and voice explanations. The runtime is dual-mode: live LLM (z-ai CLI) on the dev host, deterministic offline runtime with the same pipeline and disk-cached analyses on the deployed host. Live judge mode on the deployment lets evaluators inject their own manipulation attempts and watch them get quarantined.

### Tech stack

Python 3.12, FastAPI, Pydantic; z-ai-web-dev-sdk for the multi-agent LLM runtime and TTS voice; vanilla-JS single-file dark UI (WCAG 2.1 AA); disk-backed analysis cache; Render for deployment; 16-case test suite covering the injection shield, citation gate and portfolio caps.

### Screenshots

![SignalDesk hero — the research desk: 12 company cards, KPIs, live verdicts](assets/01-hero.png)

![Judge mode: a prompt-injection attempt is quarantined before any model sees it](assets/04-judge-mode-injection-blocked.png)

![Feed screener quarantining rumours while trusted wire copy reaches the agents](assets/03-feed-quarantine.png)

![Paper portfolio with hard risk caps and stress testing](assets/07-portfolio-risk.png)

Live versions of all four views are playable on the deployed URL — including judge mode, where evaluators can paste their own manipulation attempts and watch them get blocked.

## My contribution

Solo project, so I built everything: the FastAPI backend and judge-mode feed-injection endpoints; the multi-agent prompt design (fundamentals, news, bull, bear, judge) and the sealed forecast ledger; the guardrail layer — injection shield, source-trust scorer and the citation gate with verbatim/fuzzy/fabrication matching; the deterministic quant layer (returns, volatility, Brier scoring at 0.206 on the demo run) so no number is ever invented by a model; the risk-managed paper portfolio with hard caps and stress tests; the single-file responsive UI with full WCAG 2.1 AA accessibility (keyboard-operable cards and drawer, ARIA live regions); the 16-case test suite; and the Render deployment with a dual runtime so the live URL stays fully functional without the dev-host LLM.

## What I learned

Pre-LLM screening beats post-hoc filtering: blocking injection payloads before any model sees them removed the whole class of attacks instead of patching responses. Probabilities need architecture, not prompt-asking — clamping, sealed ledgers and code-computed quant stats are what made forecasts honest (0.206 Brier vs 0.25 for guessing). And deploying an LLM app where the LLM is unavailable taught me to design dual runtimes up front. Next: outcome resolution on the live index data, and calibration tracking over longer horizons.
