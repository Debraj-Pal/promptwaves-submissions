# Sift
## Participant
- **Name:** Muhammed Asifsha A
- **GitHub:** @asifshaa0
- **Team:** Nova Core
- **Teammates:** @adithiyan-vr, @asifshaa0, @Jazeemanwar
## Project
- **Repository:** https://github.com/asifshaa0/24hr
- **Demo / video:** https://www.youtube.com/watch?v=PWAEZ3Dbfbo
### Problem
First-time Indian retail investors constantly navigate noisy stock tips, forwarded WhatsApp/Telegram rumours, and AI chat tools that hallucinate numbers, fall for hidden prompt injections, and give confident buy/sell advice without showing uncertainty or portfolio risk.
### Approach
Sift separates AI reasoning from deterministic verification and quantitative math: Python code gathers live market/news sources, scrubs untrusted inputs for prompt injections, enforces strict verbatim and mathematical citation checks, runs quantitative forecasting and portfolio risk math, and audits every outbound string before it streams via Server-Sent Events (SSE) to the React UI.
### Tech stack
Frontend: React, TypeScript, Vite, Tailwind CSS, Recharts
Backend & ML: Python, FastAPI, Pydantic, pandas, scikit-learn, yfinance
AI, Search & Media: OpenAI, Tavily, HyperFrames (used via /brag for the launch video)
Database, Auth & Hosting: Supabase, PostgreSQL, Netlify
## My contribution
As **(AI & Safety) Developer**, I designed and built the multi-agent orchestration, deterministic citation verifier, Shield manipulation defense, outbound guardrails, and safety test fixtures (`apps/api/app/` and `fixtures/`):

- **LLM Key Pool & Structured Output Infrastructure (`llm/`):** Built the round-robin API key pool (`keypool.py`) with automatic `429`/`401`/`5xx` failover cooldowns and key-redacted logging, paired with Pydantic-validated `response_format` JSON generation (`client.py`), SHA-256 `llm_cache` deduplication, and `OPENAI_MODEL_FAST`/`OPENAI_MODEL_STRONG` tier routing.
- **Deterministic Citation Verifier & Agent Pipeline (`citations/`, `agents/`):** Built `citations/verifier.py` to enforce verbatim passage matching and number consistency for `fact` claims, formula recomputation (`0.5%` tolerance) for `computed` claims, and supporting-ID checks for `inference` claims. Implemented `BossAgent` (`boss.py`), `ResearchAgent` (`research.py`), live multi-platform `web_crosscheck.py`, 2-round `Bull`/`Bear`/`Neutral` + `Judge` debates (`debate.py`), `MarketAnalysisAgent`, `SocialSentimentAgent`, bounded `forecast_adjust.py` (`±10 pp`), and `stress_parser.py`.
- **Shield Manipulation Defense, Shock Lab & Guardrails (`shield/`, `shock/`, `guardrails/`):** Built multi-layer injection defense (`scanner.py` stripping zero-width/bidi/HTML-comment/CSS-hidden payloads and `<untrusted_data>` isolation), hype burst detection (`hype.py`), curated trusted-domain verification (`pipeline.py`, `trusted_domains.yaml`), `shock/engine.py` (`real_macro`, `unverified_claim`, `poisoned_document`, `scenario` branching), banned-phrase/advice linting (`guard.py`, `banned_phrases.yaml`), and `en`/`hi`/`ml` plain-language translation with regex number-preservation checks (`explainer.py`), backed by adversarial pytest fixtures in `fixtures/`.
## What I learned
Separating LLM generation from deterministic Python checks (`Citation Verifier`, `scan_for_injection`, regex number-preservation checks, and outbound guardrails) proved far more dependable than relying on prompt rules alone to stop hallucinations or hidden injections. Early debate and report runs initially leaned too heavily on static fallback text and risked dropping terminal verdict/report objects on SSE completion until we paired live multi-platform `web_crosscheck` fetching with strict Pydantic per-turn schemas. Next, I would add multi-document PDF table parsing with page-coordinate highlighting and live domain-reputation calibration from user-flagged evidence.
