# Veridrift

## Participant

- **Name:** James Wasonga
- **GitHub:** @James-wasonga
- **Team:** Solo
- **Teammates:** None

## Project

- **Repository:** https://github.com/James-wasonga/veridrift
- **Demo / video:** https://veridrift-gilt.vercel.app (live web app) · https://www.youtube.com/watch?v=U4oZwlwnJjk (demo video)

### Problem

Market participants face a flood of fragmented filings, prices, news and social posts, where real signal sits next to conflicting narratives, coordinated hype, fabricated authority and hidden prompt injections. General-purpose AI assistants can make this worse: they state conclusions without support, invent evidence, sound more confident than the data allows, and can be steered by the very text they are asked to read. For the PromptWaves **Signal in the Noise** challenge I built Veridrift, an evidence-driven research workspace that turns noisy market information into verified, cited claims, calibrated probabilities and a transparent, risk-governed **paper** portfolio.

### Approach

Veridrift is a pipeline in which each stage may only use what the stage before it verified, and every query is bounded by an as-of cutoff (`available_at ≤ as_of`, purged validation folds, and tests proving that changing future prices cannot change a forecast).

1. **Signal Firewall.** Every document and feed item is untrusted data, never instructions. Text is sanitised (hidden HTML, zero-width and invisible characters, NFKC) and screened for instruction-like content, coordinated posting bursts, fake authority, unverified allegations and contradictions. Provenance is assigned by the server, not by the text. Each item becomes `verified`, `unverified`, `contradicted`, `suspicious` or `quarantined`, with reason codes. Held-out paraphrased injections test generalisation instead of hard-coded attack strings.
2. **Evidence Genome Engine.** Credible sources become atomic claims (entity, metric, period, value, unit, polarity, and fact, inference or scenario). The server checks every citation: the passage belongs to the as-of snapshot, the quote matches byte for byte at its stored offsets, and the period, unit and value agree. Derived figures keep their formula and inputs, and contradictions keep both passages.
3. **Adversarial Research Council.** Bull, Bear, Quant and Forensic analysts work independently on the same frozen evidence bundle with role-specific prompts, and a separate Judge resolves disagreements. Every output is schema-validated, and any claim ID outside the bundle's allowlist is rejected and retried. The provider adapter targets Claude Opus 5.5 through the Anthropic SDK (or any OpenAI-compatible endpoint) and records tokens, cost and latency per call. **Honest status:** no LLM API key has been configured, so every recorded run, including the live deployment, used a clearly labelled *deterministic baseline* built from verified claims. It is flagged in the UI and exports and never presented as LLM output.
4. **Probability Calibration Engine.** It forecasts P(20-session return beats the benchmark) with regularised logistic regression. Training uses a date-grouped expanding walk-forward with purged labels, inner purged selection of the regularisation strength, Platt calibration fitted on earlier folds only, and a block-bootstrap uncertainty band. Skill is claimed only when the bootstrap interval excludes zero over at least 24 validation dates. LLM confidence never sets a probability; the Judge's qualitative lean is shown separately.
5. **Portfolio Risk Governor.** Expected excess return comes from realised outcomes at similar historical probabilities, shrunk and penalised for uncertainty, never from the probability itself. It combines a Ledoit-Wolf covariance with SLSQP optimisation, a greedy fallback, and cash. An independent validator enforces long-only positions, a 10% position cap, a 25% sector cap, at least 10% cash and a 15% drawdown de-risking trigger. Four labelled stress tests run on every portfolio. It is **paper only**, with no brokerage code.
6. **Counterfactual Shock Lab.** Judges can paste any feed item; it passes through the same firewall. Organiser scenarios are authenticated with HMAC-SHA256 and rerun in an isolated scenario branch, which shows per-company probability deltas and portfolio changes. Unauthenticated allegations wait as *pending verification*, poisoned documents are rejected, and hypotheticals are labelled as assumptions. A fingerprint and a reproduction diff prove the committed baseline is unchanged.
7. **Forecast Commitment Ledger.** It is an append-only SHA-256 hash chain over canonical JSON, recording the previous hash, dataset hash, as-of time, model version and evidence IDs. A verify endpoint and an in-memory tamper demonstration are included. It is not a blockchain or an external timestamp, and the UI states that it cannot detect a full database rewrite.

**How it fits together:** dataset import (SHA-256 manifest, cutoff) → as-of isolation → firewall → evidence genome → council and calibrated forecast → risk governor → ledger commit → research UI and exports. Runs execute as durable jobs with live stage progress. A beginner mode in English and Hindi explains each company from the same verified claim fields, so numbers and citations survive translation, and it can read explanations aloud with browser speech.

**Market data.** The organisers' official dataset was not available during the build and has not been imported. All results come from a clearly labelled **synthetic fixture** of 24 fictional `SYN-*` companies, with 15,500 price rows, about 1,000 documents and sealed post-cutoff outcomes held out from research. No live market feeds, external market APIs or web search are used. Ingestion is schema-adaptive, so the official data can be imported when it is available.

**Verified results (synthetic fixture only, not official market analysis):**

- **Signal Firewall:** 73 of 73 labelled manipulative items were handled correctly, with 0 false positives among 898 legitimate items. All 5 prompt injections were quarantined and all 42 coordinated-hype posts were flagged.
- **Forecasting:** walk-forward Brier score 0.24985 vs 0.2499 for the base rate (2,016 validation samples). The skill interval includes zero, so the engine claimed **no reliable skill** and kept probabilities near the base rate (46–51%), by design.
- **Paper portfolio:** 74% cash, 4 holdings, and all 7 constraint checks pass. The walk-forward backtest after 15 bps costs returned −9.7% (Sharpe −1.16, max drawdown 13.3%) against the benchmark's −18.9% (Sharpe −0.65, max drawdown 34.7%). The portfolio did not beat the benchmark's Sharpe, and the smaller loss comes mainly from holding cash, not from skill.
- **Shock Lab and reproducibility:** an authenticated rate cut was accepted, a fraud rumour stayed pending, a poisoned document was rejected and a hypothetical was labelled. The baseline was unchanged in all four cases (reproduction difference ≤ 5e-7), and a fresh database reproduces the probabilities to 6 decimal places.
- **Tests:** 104 backend pytest cases pass, and 12 Playwright end-to-end tests (desktop and mobile) pass against the live production deployment.

### Tech stack

- **Frontend:** Next.js 16.5 (App Router), React 19, TypeScript 5, Tailwind CSS 4, Radix UI, Recharts
- **Backend:** Python 3.13, FastAPI, Pydantic 2, SQLAlchemy 2 + Alembic, Uvicorn, a durable in-process job worker
- **Database:** SQLite (WAL + FTS5 full-text search) on a Railway persistent volume; PostgreSQL URLs are also supported
- **Quantitative and ML:** pandas, NumPy, scikit-learn (logistic regression, Platt calibration, Ledoit-Wolf), SciPy (SLSQP)
- **AI:** Anthropic Python SDK (Claude Opus 5.5 council, optional) and an OpenAI-compatible adapter, with a labelled deterministic baseline when no key is set
- **Security and integrity:** SHA-256 dataset manifests and hash-chained ledger, HMAC-SHA256 scenario signing, admin and judge access keys, mutation rate limiting, safe zip upload handling, non-root container
- **Testing:** pytest, Playwright, Ruff, ESLint, `tsc`
- **Deployment and tooling:** Docker and Docker Compose, Railway (API), Vercel (web), GitHub-triggered continuous deployment, Claude Code (AI-assisted implementation)

## My contribution

I worked solo and was responsible for Veridrift's direction from start to finish. I identified the problem: AI research tools that invent evidence and overstate confidence in noisy, manipulable markets. I conceived Veridrift around seven interlocking mechanisms and wrote the master build specification that defines them. It sets the requirements the whole system is built on:

- every factual claim must be verified against an exact source passage;
- all data access is bounded by an as-of cutoff;
- language-model confidence must never set a forecast probability;
- the portfolio stays paper-only under an independent risk validator;
- judge shocks run in isolated branches that cannot alter the committed baseline.

I planned the phased, branch-by-branch build and directed its implementation with **Claude Code (Claude Opus 5.5)**, which generated most of the code, tests and documentation from my specification. Those commits carry a co-author trailer, and the repository discloses this. I reviewed each phase's test and evaluation results, and I kept the honest "no reliable skill" forecasting result rather than presenting stronger-looking numbers. I directed the interface modernisation and the English/Hindi beginner mode. I approved and directed the production deployment on Railway and Vercel, including judge access keys, and I manage the GitHub repository and this submission.

## What I learned

Writing a precise specification first, then building in gated phases with tests at each step, let me move quickly with an AI coding assistant without losing control of correctness. The most useful result was a negative one: on the synthetic data the forecasting engine found no reliable skill, and the system said so and held mostly cash instead of manufacturing confidence. That showed me why evidence verification, calibrated uncertainty and risk controls that sit outside the language model matter more than a persuasive narrative. Veridrift has not yet run on the official dataset or with the live LLM council, its claim extraction is rule-based, and its firewall figures come from the fixture's own labels, so next I would validate it on real data, measure the LLM council's accuracy and cost, and publish the ledger's head hash externally.
