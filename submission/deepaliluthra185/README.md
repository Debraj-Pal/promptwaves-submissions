# Cite & Invest

## Participant
- **Name:** Deepali Luthra
- **GitHub:** @Deepaliluthra185
- **Team:** Solo
- **Teammates:** None

## Project
- **Repository:** https://github.com/Deepaliluthra185/Cite-Invest
- **Demo / video:** https://drive.google.com/file/d/1XWYVIrR08bNV0Seebk2gHKFtutexC9h-/view?usp=sharing

### Problem
Millions of first-time retail investors in India make financial decisions based on unverified WhatsApp tips, social media hype, and sensational headlines rather than primary disclosures. Meanwhile, standard AI research assistants frequently hallucinate numbers that exist in no filing, omit verifiable sources, make overconfident calls without calibrated probabilities, and are easily steered by planted rumors or hidden prompt injections.

### Approach
**Cite & Invest** (powered by the **Pramaan engine**) is an evidence-first, point-in-time Indian equity research and rule-based paper-portfolio platform built to be right, sourced, and hard to fool:
- **Point-in-Time & Live Data Layer:** Uses a strict `PointInTimeDataStore` (`as_of` cutoff enforcement on `comp-in-v1.0` for zero-lookahead evaluation) paired with a `yfinance` (`.NS`) live NSE market quote adapter and a Live Judge Feed for real-time event and shock injection.
- **Provenance-First Fact Store & Deterministic Python Math:** Resolves facts by Trust Tier (`Tier 1 Regulatory Filing > Tier 2 Company Release > Tier 3 Reputed Media > Tier 4 Social Tip`), computes all YoY/QoQ growth rates, margins, and valuation ratios in deterministic Python with full input `fact_id` and `SPAN_*` provenance, and validates every sentence through a three-gate `ClaimVerifier` (`■ Supported`, `✕ Contradicted`, `□ Unverifiable`).
- **Multi-Agent Debate & Calibrated Forecasting:** Four tool-only specialist agents (`Fundamentals`, `Governance`, `EventsNews`, `Valuation`) and a 5-category red-flag scanner feed into a `Bull / Bear / Skeptic → Judge` debate that admits only filing-supported claims, alongside a walk-forward calibrated ensemble (`LogisticRegression` + `HistGradientBoostingClassifier`, `0.1751` Brier score vs. `0.2504` naive baseline) that explicitly abstains when evidence is thin.
- **Adversarial Quarantine & Deterministic Risk Control:** Untrusted text and pasted WhatsApp tips run inside a tool-less `QuarantinedReader` (`allow_tools=False`, blocking `56/56` adversarial attacks at `0.00%` ASR), while a non-LLM allocator enforces fractional Kelly sizing, position/sector caps, and drawdown circuit breakers (`2.3557` Sharpe, `1.287 ms` market shock reaction) with multilingual plain-English explanations (`EN`, `HI`, `PA`, `TA`) and zero buy/sell advice.

### Tech stack
Python, FastAPI, SQLite, scikit-learn (LogisticRegression, HistGradientBoostingClassifier, Isotonic/Platt Calibration), Gemini API (CachedLLMClient + DeterministicMockProvider), yfinance, Next.js (App Router), TypeScript, Tailwind CSS, visx, pdf.js (AI coding assistants used during development: Google Antigravity / Gemini)

## My contribution
I architected and built **Cite & Invest** end-to-end as a solo participant—designing the strict point-in-time data layer and `OutsideKnowledgeGuard`, the deterministic Python financial calculator and three-gate `ClaimVerifier` (`0.00%` hallucination rate and `100%` citation precision across `49/49` claims), the tool-less `QuarantinedReader` and 56-case adversarial prompt-injection suite, the walk-forward calibrated forecaster and fractional-Kelly risk engine, and the monochrome editorial Next.js frontend featuring clickable `pdf.js` citation spans, multilingual vernacular explanations (`EN/HI/PA/TA`), a Live Judge Feed, and an interactive Spotlight Onboarding Tour.

## What I learned
Separating deterministic arithmetic, point-in-time retrieval, and tool-less input sanitization from LLM synthesis completely eliminated hallucinated financial metrics and prompt-injection vulnerabilities (`56/56` blocked). On the frontend, we initially exposed too much raw quantitative telemetry at once, so shifting to progressive disclosure—plain-English verdict cards and Bull/Bear debates up front with clickable filing spans on demand—made institutional-grade rigor genuinely accessible to a first-time investor. Next, I plan to expand live XBRL ingestion across all NSE-listed companies and add real-time audio narration in Indian regional languages.
