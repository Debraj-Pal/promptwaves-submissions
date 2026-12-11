# Lumen — signal in the noise

## Participant

- **Name:** Varad Joshi
- **GitHub:** @Xombi17
- **Team:** Goa Be Chillin
- **Teammates:** @shreyshNair, @TanmayMahajan26

## Project

- **Repository:** https://github.com/shreyshNair/Lumen
- **Demo / video:** https://youtu.be/t4DZBNyz6A8
- **Live app:** https://lumen-web-eta-pied.vercel.app
- **Live API health:** https://lumen-api-lilac.vercel.app/health

### Problem

Retail investors in India face a flood of market headlines, social-media tips, RBI announcements, and quarterly results, making it hard to separate genuine signals from unverified rumours or prompt-injection attacks. Lumen researches 43 NIFTY 50 companies and outputs a calibrated, source-cited probability of beating the NIFTY 50 over the next 20 trading days, while quarantining uncorroborated rumours and hidden instructions before they can influence any forecast.

### Approach

Lumen enforces one core boundary: **models argue and translate; deterministic Python verifies citations, detects manipulation, calibrates probabilities, and sizes risk.**

1. **Frozen live snapshot:** `scripts/fetch_live.py` pulls 5 years of daily NSE prices, quarterly financials, earnings surprises, and company headlines via Yahoo Finance (`yfinance`), plus RBI press-release RSS items and 2022–2025 repo-rate decisions (43 stocks, 54,339 price rows, 316 headlines, 43 quarterly results), storing a SHA-256 manifest verified at `GET /snapshot`.
2. **Trust tiers & manipulation guard:** Every feed item and dataset document receives a source trust tier and passes an injection + rumour guard (HTML comments, zero-width/invisible Unicode, base64/hex/URL-encoded payloads, role spoofing, uncorroborated company claims, and coordinated-hype bursts). Flagged items are quarantined with exact highlighted spans and reasons (`48/48` red-team cases passing, `100%` attack block rate, `0%` false positives).
3. **Multi-agent debate & deterministic citation verifier:** Bull, Bear, and Quant/Macro analysts (`openai/gpt-oss-120b` via Groq/LiteLLM, with `gpt-oss-20b` fallback for WIPRO after daily free-tier quota) retrieve passages via BM25 and emit atomic claims with exact quotes. Code drops any claim whose quote or numbers do not match the cited passage (`112/192` claims verified across all 43 companies; `80` rejected, including `33` fabricated passage IDs) before the Judge forms a thesis and English/Hindi cards.
4. **Honest calibration & risk-capped paper portfolio:** A walk-forward-shrunk logistic baseline (`Brier = 0.2503` matching the `0.2503` base rate over `n = 2,967` observations, `ECE = 0.019`, shrink factor `λ = 0.00` so the model does not claim skill it does not have) combines with bounded Judge and historical RBI rate-sensitivity tilts (clipped to `30–70%`) and drives an inverse-volatility paper portfolio (`≤10%` per name, `≤30%` per sector, `≥10%` cash, drawdown brake, and RBI `+50 bp` / market `−10%` stress tests). On the free-tier Vercel API, the deterministic quant model and manipulation guard run live (`LUMEN_USE_LLM=0`), while `/proof` displays the full 43-company Groq LLM verification audit from `outputs/`.

### Tech stack

Python 3.12, FastAPI, Pydantic, pandas, NumPy, scikit-learn, rank-bm25, rapidfuzz, LiteLLM (Groq `openai/gpt-oss-120b` / `openai/gpt-oss-20b`), yfinance, Next.js 16.5.1, React 19, TypeScript, Tailwind CSS v4, Vercel.

### Interface preview

Visual snapshots from the live Next.js interface (home landing page, 43-stock research desk, live RBI shock diff on Market Shield, and Research Proof audit):

| Landing & Research Desk | Market Shield & Research Proof |
|---|---|
| ![Lumen landing page](assets/00-home.jpg) | ![Market Shield live shock diff](assets/04-shield.png) |
| ![Market Research Desk](assets/01-desk.png) | ![Research Proof audit](assets/05-proof.png) |

## My contribution

I owned the frontend experience, Vercel serverless deployment, and demo showcase for **Team Goa Be Chillin**:

- **Editorial landing page & interactive shock console (`apps/web`):** Built the root landing page (`src/app/page.tsx`, `src/app/landing.css`) with custom imagery (`lumen-prism.webp`, `lumen-evidence.webp`), `prefers-reduced-motion`-gated animations, a live snapshot KPI strip, calibration comparison band, research FAQ, and the interactive `ShockPreview` widget (`src/components/ShockPreview.tsx`) using `aria-live` updates across rate-hike, fraud-rumour, and poisoned-document scenarios.
- **Research UI overhaul & Next.js 16.5.1 upgrade:** Upgraded the web workspace to Next.js 16.5.1 / React 19; built `Navigation.tsx` with `aria-current="page"` tracking; added live symbol/sector search filtering and abort-safe retry recovery to `/desk`; redesigned `/portfolio` with cash-first allocation, human-readable RBI/market stress labels (`en-IN` formatting), and empty-position guidance; rebuilt `/shield` into a two-column shock submission and quarantine inspection console (`aria-pressed` presets, `401`/`429`/`503` error messages); and refined `/company/[code]` and `/proof` layouts while keeping ESLint `jsx-a11y` and WCAG AA contrast (`≥ 8.15:1` across UI pairs via `check-contrast.mjs`) green.
- **Vercel deployment & serverless readiness:** Packaged the FastAPI + `lumen` monorepo engine as a Vercel Serverless ASGI service (`vercel.json`, `vercel_api.py`, `pyproject.toml`, `.vercelignore`), deployed both the Next.js frontend and FastAPI API to Vercel, and added synchronous `/ready` fallback initialization in `apps/api/main.py` to handle `LUMEN_PRELOAD=0` serverless cold starts cleanly.
- **Demo video & visual documentation:** Captured the 6 application screenshots (`docs/screenshots/00-home.png`–`05-proof.png`), updated the repository README with live links and team attribution, and recorded the walkthrough demo video (`https://youtu.be/t4DZBNyz6A8`).

## What I learned

Surfacing deterministic verification and highlighted injection spans directly in the UI makes an AI finance tool dramatically more credible than displaying an opaque confidence number—users can inspect the exact passage behind any claim or see why a rumour was quarantined. Deploying a stateful Python research engine to Vercel serverless also highlighted how `LUMEN_PRELOAD=0` cold starts require clean `/health` vs `/ready` separation, lazy desk initialization, and resilient client retry states. Next, I would stream `/feed` shock re-runs over Server-Sent Events and back serverless state with an external database rather than process memory and local SQLite.
