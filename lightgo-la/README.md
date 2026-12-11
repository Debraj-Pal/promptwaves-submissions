# MoiraiFlow

[![Rust](https://img.shields.io/badge/Language-Rust-orange.svg)](https://www.rust-lang.org/)
[![GUI](https://img.shields.io/badge/GUI-eframe%20%2F%20egui-blue.svg)](https://github.com/emilk/egui)
[![Market](https://img.shields.io/badge/Market-NSE%20%2F%20NIFTY%2050-green.svg)]()
[![License](https://img.shields.io/badge/Disclaimer-Educational%20Only%20(Non--SEBI)-lightgrey.svg)]()

> **A native Rust 2D node-canvas desktop studio that separates deterministic security and citation verification from multi-agent LLM reasoning for Indian equities (NSE / NIFTY 50).**

- **Demo Video:** [Watch on YouTube](https://youtu.be/JyJLfMxi218)
- **Repository:** [lightgo-la/promptwaves_MoiraiFlow](https://github.com/lightgo-la/promptwaves_MoiraiFlow)
- **Author:** YoHan Lee ([@lightgo-la](https://github.com/lightgo-la)) — Solo Project

---

## 📌 Problem Statement

Retail and beginner investors researching Indian equities (**NSE / NIFTY 50**) face two compounding risks when relying on AI assistants:

1. **Unfiltered Noise & Prompt Injections:** Social feeds contain unverified rumors, pump-and-dump hype, and adversarial prompt injections that standard LLM assistants ingest blindly and amplify into overconfident buy/sell calls.
2. **Hallucinated Citations & Uncalibrated Risk:** Even multi-agent AI setups frequently fabricate or distort document citations and output extreme probabilities without risk controls, pushing beginners into concentrated, high-drawdown portfolios.

---

## 💡 Approach & 4-Stage Pipeline

MoiraiFlow decouples deterministic verification from probabilistic LLM reasoning across a transparent **4-stage pipeline**:

```text
[Raw News / Filings / Social Feeds]
                │
                ▼
┌────────────────────────────────────────────────────────┐
│ 1. SENTINEL (Pre-Reasoning Defense)                    │
│    • Unicode-stripping normalization (zero-width/space)│
│    • Quarantines prompt injections, rumors & hype      │
│    • Exempts official NSE rebuttals                    │
│    • Outputs indexed [DOC-ID:P#] passages only         │
└───────────────┬────────────────────────────────────────┘
                │
                ▼
┌────────────────────────────────────────────────────────┐
│ 2. GROUNDED 3-AGENT DEBATE                             │
│    • Bull, Bear, and Macro-Quant agents                │
│    • Argues strictly from Sentinel-cleared evidence    │
│    • Runs offline (deterministic rules) or via LLMs    │
└───────────────┬────────────────────────────────────────┘
                │
                ▼
┌────────────────────────────────────────────────────────┐
│ 3. FACT-CHECKER & CALIBRATED JUDGE (Rust)              │
│    • Audits uncited, mismatched, or distorted claims   │
│    • DiscardedDistorted blocks citation hijacking      │
│    • Ties (<= 0.15) resolved via Macro-Quant -> Hold   │
│    • Brier-score calibration shrinks prob to [.15, .85]│
└───────────────┬────────────────────────────────────────┘
                │
                ▼
┌────────────────────────────────────────────────────────┐
│ 4. RISK-CONSTRAINED INR PORTFOLIO & EXPLAINER          │
│    • NSE Large-Caps + Defensive ETFs                   │
│    • Caps: Max Position, Max Sector, Max Drawdown      │
│    • Plain-English rationale & non-SEBI disclaimer     │
└────────────────────────────────────────────────────────┘

```

### Stage Breakdown

1. **Sentinel (Pre-Reasoning Defense):** Screens news, filings, and social feeds before any agent sees them. It quarantines prompt injections (including zero-width and whitespace-obfuscated attacks), unverified rumors (official NSE rebuttals are exempt), and promotional hype. Only indexed `[DOC-ID:P#]` passages pass through.
2. **Grounded 3-Agent Debate:** **Bull**, **Bear**, and **Macro-Quant** agents argue strictly from Sentinel-cleared evidence. They run fully offline on a deterministic rule engine or connect to external LLMs (**OpenAI**, **Google Gemini 4 Carbon**, **Anthropic Claude**, or local **Ollama**).
3. **Fact-Checker & Calibrated Judge:** Audits every claim in deterministic Rust. It discards uncited claims, mismatched IDs, and citation-hijacked or polarity-inverted claims. Bull/Bear ties ($\le 0.15$) are resolved by the Macro-Quant anchor and default to `Neutral/Hold`. Brier-score calibration shrinks extreme probabilities into `[0.15, 0.85]`.
4. **Risk-Constrained Simulated INR Portfolio & Explainer:** Allocates across NSE large-caps (`TCS`, `INFY`, `RELIANCE`, `HDFCBANK`, `SUNPHARMA`) and defensive ETFs (`GOLDBEES`, `LIQUIDBEES`). Uses live and 3-month empirical drawdown data while enforcing **Max Single Position**, **Max Sector Weight**, and **Max Drawdown** caps. Includes plain-English explanations and non-SEBI educational disclaimers.

---

## 🛠️ Tech Stack

| Category | Technologies |
| --- | --- |
| **Core & UI** | Rust, `eframe` / `egui` (`egui::Painter`) |
| **Networking** | `ureq` (pure-Rust HTTP client) |
| **AI / LLM Providers** | OpenAI-compatible APIs, Google Gemini 4 Carbon, Anthropic Claude, Local Ollama |
| **Market Data** | `yfinance` (Python), Yahoo Finance v8 REST API, Upstox v2 API, Offline 3-month snapshot |
| **Testing** | Native Rust Unit Tests, Interactive Adversarial Test Toggle |

---

## 🚀 Key Engineering Contributions

* **Adversarial Defense (Sentinel):** Built a Unicode-stripping normalization pipeline that detects and blocks zero-width and spacing-obfuscated prompt injections prior to LLM ingestion.
* **Deterministic Citation Integrity (Judge):** Implemented a semantic-alignment and polarity cross-checker (`DiscardedDistorted`) that prevents citation hijacking and polarity inversion, backed by unit tests and an interactive **Adversarial Test** toggle in the UI.
* **Resilient Multi-Provider LLM Client:** Engineered a lightweight client featuring thought-aware response parsing, automatic retry-without-temperature fallback for reasoning models, live `/models` endpoint discovery, and automatic API-key redaction from saved settings files.
* **4-Tier Market Data Fallback:** Designed a fault-tolerant market data pipeline (`yfinance` $\rightarrow$ Rust Yahoo v8 $\rightarrow$ Upstox v2 $\rightarrow$ Offline 3-month snapshot) with identical empirical drawdown calculations across all tiers, plus `CREATE_NO_WINDOW` handling to eliminate console flashes on Windows.
* **60 FPS Node Canvas & Design Studio:** Built a responsive 2D node-canvas interface featuring a 20-preset **Canvas Design Studio** composed from modular `GridStyle`, `CardStyle`, and `WireStyle` primitives.

---

## 🧠 Key Takeaways & Roadmap

### What I Learned

* **Deterministic Guardrails > Prompt Guardrails:** Prompt-injection and citation-integrity defenses are significantly more reliable when implemented as deterministic Rust code rather than extra LLM system prompts.
* **Polarity Matters:** Verifying that a claim's sentiment/polarity aligns with its cited source is just as critical as verifying that the citation ID exists.
* **Provider Heterogeneity:** Integrating multiple LLM backends highlighted major structural differences in reasoning-model outputs, requiring resilient parsing and parameter fallbacks.

### Future Roadmap

* [ ] Broaden the adversarial test suite with more complex multi-turn injection and subtle semantic-drift benchmarks.
* [ ] Extend equity coverage beyond the initial NIFTY 50 large-cap universe.

---

## ⚠️ Disclaimer

*MoiraiFlow is an educational and research simulation tool. It is **not** registered with SEBI (Securities and Exchange Board of India) and does not constitute financial or investment advice.*

```
