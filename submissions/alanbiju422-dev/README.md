# STOCKWISE AI

## Participant
- **Name:** Alan Biju
- **GitHub:** [@alanbiju422-dev](https://github.com/alanbiju422-dev)
- **Team:** Solo
- **Teammates:** None

## Project
- **Repository:** https://github.com/alanbiju422-dev/STOCKWISE-AI
- **Live Website:** https://stockwise-ai-seven.vercel.app/
- **Demo / Video:** https://youtu.be/dyT_ogB-u6I

**Verify the Market. Challenge the Signals.**

STOCKWISE AI is an **evidence-first research workbench for Indian equities**, built for the PromptWaves theme **Signal in the Noise**. Instead of handing users one confident score or an AI-written opinion, it checks claims before they are trusted, separates verified evidence from rumours, explains every number it produces, argues both sides of the case, and tests its own forecasts against history.

The core idea is simple: **untrusted information must pass through a firewall before it can influence analysis**, and every conclusion must be traceable back to the evidence, the formula and the limitations behind it.

| At a glance | |
| :--- | :--- |
| **Instruments** | Reliance Industries (`RELIANCE.NS`), HDFC Bank (`HDFCBANK.NS`), Infosys (`INFY.NS`), benchmarked against NIFTY 50 (`^NSEI`) |
| **Live data** | Yahoo Finance via `yfinance` (quotes, price history, fundamentals) and Google News India RSS |
| **Core engines** | Information Firewall, TF-IDF evidence matching, deterministic research score, Bull/Bear/Risk/Chief Judge debate, walk-forward calibrated forecast, paper portfolio with stress tests |
| **Role of AI** | Google Gemini is **optional** and only refines written commentary; it never sets scores, verdicts or firewall decisions |
| **Scale of the build** | 12 React workspace pages, 11 FastAPI routers (54 `/api` operations), 20 database tables, 4 Alembic migrations |

> **Educational disclaimer:** STOCKWISE AI is an educational research and paper-trading tool. It does not place real trades, connect to brokers, give personalised financial advice or guarantee any investment outcome. Scores and forecasts are experimental research indicators, not predictions of returns.

### Problem

Indian retail investors face far more information than they can verify: price moves, ratios, technical indicators and a constant stream of headlines, forwarded "tips" and alleged leaks. Fake regulatory alerts and lookalike domains imitating SEBI, RBI, NSE or BSE can spread faster than real disclosures, and pasted documents can even hide instructions designed to manipulate AI summarisers.

At the same time, most tools reduce everything to a single rating or a fluent AI paragraph. They rarely show which inputs were missing, which signals contradicted each other, whether a forecast was ever checked against real outcomes, or what risk a position would add to a portfolio. The result is that noise looks like signal, and users cannot independently challenge the conclusion they are given.

| Noise | What STOCKWISE AI does about it |
| :--- | :--- |
| Rumours, fake authority and guaranteed-return claims | Screens every submission through an Information Firewall before it can reach the score |
| Claims that do not match their cited source | Compares claims against source passages and reports matching and contradicting excerpts |
| Opaque ratings that hide missing data | Uses a published formula, shows each component, and re-weights honestly when data is missing |
| One-sided narratives | Runs structured Bull, Bear and Risk arguments, a rebuttal round and a Chief Judge synthesis |
| Untested predictions | Validates forecasts with chronological walk-forward backtesting and keeps them "Uncalibrated" when they do not beat a baseline |

### Approach

STOCKWISE AI follows four design rules across the whole system:

1. **Deterministic core.** All financial calculations, verification and firewall decisions work without any AI key and produce the same result for the same inputs.
2. **Verify before use.** External text, links and documents are treated as untrusted until the firewall accepts them.
3. **Honest data states.** Values are labelled `LIVE`, `CACHED`, `UNAVAILABLE` or `SAMPLE DATA`; forecasts are labelled calibrated or `Uncalibrated`. Missing data is never filled with invented numbers.
4. **AI only where language helps.** Gemini may rewrite summaries for readability, but it receives only computed results and cannot change them.

#### How the pieces fit together

```mermaid
flowchart LR
    Data["Yahoo Finance + Google News RSS"] --> Cache["Cached market and news data with freshness labels"]
    User["User claims, links, documents, PDFs"] --> FW["Information Firewall"]
    FW -->|"ACCEPT only"| Evidence["Verified evidence pool"]
    FW -->|"QUARANTINE / REJECT"| Audit["Logged and excluded from scoring"]
    Cache --> Score["Deterministic research score"]
    Evidence --> Score
    Score --> Debate["Bull / Bear / Risk / Rebuttal / Chief Judge"]
    Cache --> Forecast["Walk-forward calibrated 4-week forecast"]
    Score --> Report["16-section research report (PDF / Markdown)"]
    Debate --> Report
    Forecast --> Report
    Debate -.->|"optional wording refinement"| Gemini["Google Gemini"]
    Score -.->|"optional summary"| Gemini
```

#### 1. Market data and news with honest fallbacks

- **Market data:** quotes, fundamentals and price history across eight ranges (1D to 5Y) come from Yahoo Finance through `yfinance`. Multi-stock requests fetch in parallel using a bounded pool of four worker threads that only perform network calls, while all database writes stay on the request thread for safety.
- **Caching:** a thread-safe in-memory cache (256 market entries, 5-minute lifetime) with "single-flight" locking stops duplicate upstream calls. Successful results are also stored in the database, with price history cached separately per range so a 3-month chart never overwrites a 1-year one.
- **Failure handling:** if Yahoo Finance fails, the last genuine stored value is returned as `CACHED` with its original timestamp; if nothing exists, the value is `UNAVAILABLE`. Forecast evaluation uses the actual historical closing price for the due date, never today's price.
- **News:** Google News India RSS is parsed safely with `defusedxml` (1 MB cap); NewsAPI is used instead if a key is configured. Headlines are tagged as verified-source or needs-verification. Offline placeholder headlines are labelled `SAMPLE DATA` and are excluded from scoring.

#### 2. Information Firewall and source verification

This is the heart of the "Signal in the Noise" approach. Every claim, link or document goes through several independent checks before it is allowed to affect research.

**Source credibility.** Domains are classified by exact domain matching into tiers: primary official sources (for example `nseindia.com`, `bseindia.com`, `sebi.gov.in`, `rbi.org.in` and the companies' investor-relations sites), established financial media, suspicious domains (lookalike regulator names, high-risk extensions such as `.xyz`, stock-tip keywords), or unverified general sites.

**Safe retrieval.** Source pages are fetched through a hardened HTTP client that blocks private, loopback and internal network addresses and checks the resolved IP at connection time. Responses are size-limited (512 KB), redirects are re-validated, and soft-404 or bot-challenge pages are detected so they cannot count as evidence.

**Claim-to-evidence matching.** The passage verifier extracts up to 8 factual claims (financial results, announcements, numbers, dates, performance and market claims), splits the source into sentence-aligned passages, and scores each claim using:

- word-level **TF-IDF cosine similarity** plus character 3-gram similarity,
- numeric consistency checks (do the figures actually match?),
- negation and direction checks (does the source say the opposite?).

Each claim receives one of five verdicts: `VERIFIED`, `PARTIALLY VERIFIED`, `CONTRADICTED`, `INSUFFICIENT EVIDENCE` or `NEEDS HUMAN REVIEW`, along with the exact matching or contradicting passage. A 100-point evidence-quality rubric breaks down why:

| Source reliability | Source type | Text match | Corroboration | Date available | No contradiction |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 30 | 15 | 25 | 15 | 10 | 5 |

An important anti-spoofing rule applies: if a source URL could not be independently retrieved, text pasted by the user can never earn `VERIFIED` status or official-source trust.

**Manipulation and prompt-injection screening.** Six rule-based manipulation checks look for missing or invalid sources, lookalike and suspicious domains, claims attributed to SEBI/RBI/NSE/BSE without an official source, guaranteed or extraordinary return promises, and claim–evidence mismatch, plus pump-and-dump language patterns. Prompt-injection rules (such as "ignore previous instructions") run on normalised text after Unicode normalisation, HTML and URL decoding, invisible-character removal and Base64 decoding, so hidden instructions are harder to disguise.

**Documents and PDFs.** Text files (up to 256 KB) and PDFs (up to 2 MB and 30 pages, encrypted files rejected) are extracted safely with `pypdf`. The raw bytes are hashed with SHA-256 and stored, with a clear note that the hash proves the file has not changed since upload, not that its content is true.

**Final decision.** The firewall returns one of four actions:

| Action | Meaning |
| :--- | :--- |
| `ACCEPT` | Credible, corroborated and clean; eligible to influence the news component of the score |
| `REQUEST VERIFICATION` | Not harmful, but not yet corroborated |
| `QUARANTINE` | Manipulation signals or unverified rumour; logged but blocked from scoring |
| `REJECT` | Prompt injection, spoofed authority or contradicted claim; blocked |

#### 3. Explainable research score

The Research Desk calculates an experimental directional indicator between −1 and +1:

```text
S = 0.35 × F (Fundamentals) + 0.25 × N (Verified News) + 0.40 × M (Market)
```

| Component | What it uses |
| :--- | :--- |
| **F — Fundamentals** | Sector-aware trailing P/E, ROE, net profit margin, revenue growth and debt-to-equity (debt-to-equity is skipped for banks, where it is not meaningful) |
| **N — Verified News** | Financial-lexicon sentiment over **only** verified claims, firewall-accepted items and verified-source headlines; rumours and sample data are excluded |
| **M — Market** | Six-month momentum and moving-average trend, 14-day RSI and annualised volatility |

When a component is unavailable, it is marked `UNAVAILABLE` and the remaining weights are re-normalised in proportion, rather than treating missing data as zero. The page shows both the original and the effective weights, every metric's contribution, and risk indicators (annualised volatility, maximum drawdown, RSI and recent returns) with a Low / Moderate / High risk label. The result is stored in research history so changes can be compared over time.

#### 4. Bull, Bear, Risk and Chief Judge analysis

A single summary tends to confirm whatever it starts with. The debate engine instead builds a grounded evidence pool, with every item tagged by an evidence ID, and keeps rejected or quarantined claims in a separate list. It then runs:

1. **Bull Analyst:** the strongest supported case for the stock, its assumptions and its weaknesses.
2. **Bear Analyst:** weak metrics, drawdown history, overbought signals, missing-news blind spots and integrity warnings from blocked submissions.
3. **Risk Analyst:** volatility, drawdown, RSI extremes, sector-specific risks (for example refining cycles, bank credit quality, IT spending and currency exposure) and data gaps.
4. **Round 2 Rebuttal:** the Bull directly answers the Bear's main risk, and the Bear challenges the Bull's main catalyst, citing evidence IDs.
5. **Chief Judge:** summarises agreements, disagreements, evidence quality, confidence and a list of **rejected unsupported claims**.

The Bull, Bear, Risk and Rebuttal roles are **rule-based and deterministic**. They are not independent LLM agents, which keeps them reproducible, cheap and impossible to manipulate through injected text. Only the Chief Judge's final thesis and explanation can optionally be reworded by Gemini (see section 9). Each debate is saved as one session with four agent records, labelled as either deterministic or Gemini-assisted.

#### 5. Walk-forward forecasting and calibration

The Forecast Centre estimates the probability that a stock will outperform the NIFTY 50 over the next four weeks (20 trading days).

- **Same features in testing and live use:** both backtesting and live forecasts call one shared feature function using a fixed 126-trading-day window: relative momentum (37%), moving-average trend (27%), RSI balance (16%) and volatility/drawdown adjustment (20%). Probabilities are kept between 15% and 85% and shrink toward 50% when data is incomplete. This avoids the common mistake of testing one model and deploying a slightly different one.
- **Chronological validation:** financial data is time-ordered, so random train/test splits leak future information. The backtest walks forward through 1, 2 or 5 years of history in non-overlapping 20-day steps, using only data available at each point, with a 60/40 time-ordered split and an explicit gap so no test prediction overlaps a training target.
- **Calibration:** two methods, Platt scaling and isotonic regression (PAVA), are implemented directly in NumPy/Python. Calibration is only accepted when there are at least 30 observations, 12 out-of-sample observations and 4 distinct test dates, **and** the calibrated Brier score beats both the uncalibrated score and the 0.25 coin-flip baseline. Otherwise the forecast is honestly shown as `Uncalibrated`.
- **Accountability:** every forecast is stored with a 28-day due date and later graded against actual prices. Accuracy and Brier score are only shown after at least three forecasts have matured. Long backtests can also run in the background without blocking the app.

#### 6. Market Shock Simulator

To demonstrate the firewall in action, the Shock Lab runs three scenarios (a real RBI-style liquidity announcement, a fake fraud rumour, and a "poisoned" document containing hidden instructions) or a custom event. It records the research score before and after, and only re-scores when the firewall returns `ACCEPT`. A blocked rumour or poisoned document therefore produces a **zero score change**, which makes the protection visible to the user.

#### 7. Paper portfolio and stress testing

Users can build multiple paper portfolios with buy, partial sell, full sell and remove actions. Every transaction is logged, realised and unrealised profit and loss are tracked, and database row locking on PostgreSQL prevents two simultaneous sells from overselling a holding.

Portfolio analytics include sector exposure, a diversification score, annualised volatility, maximum drawdown, **beta against the NIFTY 50**, a **Sharpe ratio** (using an indicative 6.5% Indian risk-free rate) and a six-month performance curve against the index. Users can set their own concentration, sector and drawdown limits and receive warnings when they are breached. The Stress Lab applies five preset scenarios (broad market fall, single-stock fall, sector shock, multi-stock contagion and recovery) or custom per-stock shocks, without changing the actual holdings.

Value at Risk, Expected Shortfall, automatic stop-loss orders and position-sizing algorithms are **not** implemented in this version.

#### 8. Research reports and evidence traceability

- **Research reports:** a 16-section dossier combines the market snapshot, score breakdown, risk analysis, debate, forecast, supporting evidence, contradictory or quarantined evidence, limitations and disclaimer. It is saved, linked to the exact debate and forecast it used, and exported as a server-generated **PDF** or **Markdown** file.
- **Research Memory:** compares the latest research with the previous run (score, forecast, risk level, judge thesis and new supporting or contradicting evidence), so users can see *why* a conclusion changed.
- **Daily Briefing:** a timestamped digest of the index, tracked stocks, live headlines, verified developments and flagged rumours.

#### 9. Where AI is used, and where it is not

| Part of the system | How it works | Uses Gemini? |
| :--- | :--- | :--- |
| Market data, risk metrics, research score | Deterministic calculations | No |
| Source tiers, TF-IDF matching, verdicts | Deterministic rules and statistics (no neural model) | No |
| Manipulation and prompt-injection screening, firewall actions | Deterministic rules | No |
| Bull, Bear, Risk and Rebuttal | Rule-based, evidence-grounded templates | No |
| Forecast and calibration | Statistical model with Platt/isotonic calibration | No |
| Research Desk summary | 3–4 sentence plain-English commentary on the computed results | Optional |
| Chief Judge thesis and explanation | Deterministic synthesis, optionally reworded via structured JSON | Optional |

**How the Gemini integration is controlled:**

- It runs only if `GEMINI_API_KEY` is configured on the server; otherwise the app reports `NOT_CONFIGURED` and every feature still works.
- It receives only already-computed scores and summaries, **never** raw web pages or uploaded documents, so injected instructions cannot reach the model.
- Each response is validated and screened for buy/sell instructions, guaranteed-return language and certainty claims. Violations are discarded (`FILTERED_FALLBACK`) and the deterministic text is shown instead.
- Usage is capped per visitor IP (4 per minute with a cooldown), globally (30 per minute) and per day (400), with timeouts and a single retry. When limits or errors occur, the app falls back to deterministic output.
- Every output is labelled, so users always know whether text was written by rules or by Gemini.

**Why this matters for a human researcher:** the user can open the exact formula and weights, see which data was missing, read the matching and contradicting passages for each claim, view the claims the firewall rejected, compare the Bull and Bear arguments, check whether the forecast is calibrated, and export everything in a report. STOCKWISE AI is designed to support the user's judgement, not replace it.

#### 10. Engineering foundations

**Security and visitor isolation**

- Judges and visitors can use every feature without logging in. Each browser gets an anonymous session ID, and all personal data (portfolios, reports, research history, debates, claims, firewall decisions, forecasts and shock events) is filtered by that ID. Requests for another visitor's records return "not found".
- Administrative job endpoints stay protected by an admin token, compared in constant time, and fail closed in production if no token is set.
- Per-IP rate limits with cooldowns (standard, expensive, AI and authentication tiers) return clear HTTP 429 messages. Spoofed forwarding headers are ignored unless they come from a trusted proxy, and limits are never keyed on the changeable session ID.
- Other safeguards include a 4 MB request limit, safe XML parsing, filename validation, strict CORS, and browser security headers (CSP, HSTS, frame denial) on the frontend.

**Database**

SQLAlchemy 2.0 models (20 tables) run on SQLite locally and are written to be PostgreSQL-compatible. Four non-destructive Alembic migrations cover the full schema, foreign-key hardening for older databases, column widening that fixed a PostgreSQL-only text truncation error (with a downgrade guard that refuses to lose data), and the per-visitor session columns added without touching existing rows.

**Testing and validation (run locally)**

| Check | Result |
| :--- | :--- |
| Backend `pytest` (16 files, hermetic, mocked external data) | 86 passed, 3 skipped (the skipped tests are opt-in live API and PostgreSQL tests) |
| Frontend Vitest + React Testing Library (4 files) | 26 passed |
| Playwright browser tests (headless Chrome, mocked API) | 2 passed |
| Ruff (Python) and ESLint (zero-warning mode) | No issues |
| Vite production build | Successful |
| `pip-audit` and `npm audit` | No known vulnerabilities |

Tests cover API routes, SSRF blocking, rate limits and spoofed headers, visitor isolation, admin protection, migrations, calibration rules, AI fallback and faithfulness filtering, portfolio flows and report export. A GitHub Actions workflow runs linting, tests, build and dependency audits on every push. These results come from local runs with mocked data; they are not cloud end-to-end tests.

**Performance**

Running the four independent network fetches for a research request in parallel reduced a cold Research Desk request from about 8.0 s to 5.3 s (around 34% faster) in an earlier local measurement against live services. The frontend lazy-loads each page and splits charting, routing and icon libraries into separate bundles.

**Deployment status**

| Layer | Status |
| :--- | :--- |
| Frontend (Vercel) | Live at https://stockwise-ai-seven.vercel.app/ |
| Backend and PostgreSQL (Render) | Deployment blueprint configured (`render.yaml`); live cloud runtime and database connection not independently verified in my final audit |
| CI and scheduled briefing (GitHub Actions) | Workflows configured |

**Known limitations:** coverage is limited to three large-cap stocks plus the index; Yahoo Finance is an unofficial data source; claim matching is lexical (TF-IDF), not a neural entailment model; official exchange filings are not crawled directly; and caches and rate limits are per process, so scaling to many servers would need shared infrastructure such as Redis.

### Tech stack

| Area | Technologies |
| :--- | :--- |
| **Frontend** | React 18, Vite 8, React Router 7, Tailwind CSS, Recharts, Lucide icons |
| **Backend** | Python 3.11+, FastAPI, Uvicorn, Pydantic v2, httpx |
| **Database** | SQLAlchemy 2.0, Alembic, SQLite (local), PostgreSQL support via `psycopg2` |
| **Data and analysis** | NumPy, Pandas, BeautifulSoup4, `defusedxml`, `pypdf`, `fpdf2` |
| **Market data** | Yahoo Finance (`yfinance`), Google News India RSS, optional NewsAPI |
| **AI** | Google Gemini REST API (optional, default `gemini-3.5-flash-lite`) |
| **Testing and quality** | pytest, Ruff, pip-audit, Vitest, React Testing Library, ESLint, Playwright |
| **Deployment** | Vercel (frontend), Render blueprint (backend and PostgreSQL), GitHub Actions |

## My contribution

I built STOCKWISE AI entirely on my own, as a solo participant. I came up with the idea, made the design decisions, wrote and integrated the code, tested it and prepared it for deployment.

- **Product and architecture:** I chose to make the project evidence-first rather than prediction-first, and designed the separation between a deterministic analytical core and optional AI commentary. I structured the backend into routes, services, models and schemas, and planned the 12-page frontend around a researcher's workflow: overview, research, verification, debate, forecast, portfolio and reports.
- **Backend and data integration:** I built the FastAPI backend and the Yahoo Finance and Google News integrations, including caching, range-isolated history storage, freshness labels and fallback behaviour. To speed up research without breaking database thread safety, I limited parallel worker threads to network calls only.
- **Verification and firewall:** I implemented the source-tier classification, the safe page fetcher, the TF-IDF and character n-gram claim matcher with numeric and negation checks, the evidence-quality rubric, the manipulation and prompt-injection rules, safe PDF handling with SHA-256 hashing, and the Market Shock Simulator that demonstrates the firewall.
- **Financial analysis:** I designed the research score and its missing-data re-weighting, the risk metrics, the rule-based Bull/Bear/Risk/Rebuttal/Chief Judge debate, the walk-forward backtest with a shared feature pipeline, and the Platt and isotonic calibration with strict acceptance rules. I also built the paper portfolio analytics (beta, Sharpe, diversification, guardrails and stress tests) and the PDF/Markdown report generator.
- **AI integration:** I added Gemini as an optional, replaceable provider, limited to two narrative tasks, with structured output validation, usage caps, an advice and certainty filter, and clear labels showing when Gemini was used.
- **Security and reliability:** I implemented connection-time SSRF protection, per-IP rate limiting that resists spoofed headers, anonymous per-visitor data isolation, the admin token guard and safe error handling.
- **Database, testing and deployment:** I designed the 20-table schema and wrote the four Alembic migrations, including fixing a PostgreSQL-only truncation bug that SQLite had hidden. I wrote the backend, frontend and browser test suites, set up GitHub Actions, and configured the Vercel frontend and the Render blueprint.

**Use of AI coding assistants:** I used AI coding assistants (Antigravity IDE and OpenAI Codex) to help with scaffolding, refactoring, writing additional tests, reviewing security and drafting documentation. I decided the architecture and the quantitative methods, reviewed the generated code, and ran the verification myself. The assistants were tools I used; they did not design or build the project on their own.

## What I learned

The most valuable decision was keeping the core deterministic. Because scores, verdicts and firewall actions never depend on an LLM, the app works without an API key, gives repeatable results, and cannot be manipulated through injected text. Gemini works well for readability, but only once it is fenced in with structured inputs, output checks and usage limits.

Financial time-series work was harder than I expected. My early forecasting setup let slightly different feature windows creep into backtesting and live use, and I had to move to one shared 126-day pipeline with an explicit gap between training and test data. I also learned to accept an honest `Uncalibrated` result rather than show a number that only looks good. External data was another lesson: Yahoo Finance and news feeds fail, slow down or return odd pages, and showing `CACHED` or `UNAVAILABLE` clearly turned out to matter more than hiding the failure.

Building everything alone taught me to rely on tests. Some problems, such as the PostgreSQL text-length error, only appear under specific conditions, so I added regression tests for migrations, visitor isolation, rate limits and AI fallback to keep refactoring safe. What did not go as far as I wanted: claim matching is still lexical, coverage is limited to three stocks, and I have not yet fully verified the cloud backend and database end to end.

**What I would improve next:**

1. Verify and monitor the Render backend and PostgreSQL deployment end to end.
2. Add a neural entailment (NLI) model alongside TF-IDF and ingest official NSE, BSE and SEBI filings directly.
3. Expand coverage toward the NIFTY 50 universe and add Value at Risk and position-sizing analysis to the paper portfolio.
4. Add user accounts and shared caching and rate limiting (for example Redis) so the system can scale beyond a single server.
