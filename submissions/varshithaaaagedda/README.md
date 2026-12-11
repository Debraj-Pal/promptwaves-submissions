# Vektor

## Participant
- **Name:** Varshitha.G
- **GitHub:** @varshithaaaagedda
- **Team:** Solo
- **Teammates:** None

## Project
- **Repository:** https://github.com/varshithaaaagedda/vektor
- **Live app:** https://vektor-wine-phi.vercel.app
- **Demo video:** https://youtu.be/FH3LED6um2g?si=P_Aig-F7GVlsSEXj
- **AI-generated explainer video:** https://youtu.be/e4PxNKlu-HY?si=wTTuJedwfQMlxM91

### Problem
First-time Indian retail investors frequently make emotional decisions based on unverified social media tips, rumours, and financial jargon. Standard AI tools are unsafe for market research because they can hallucinate citations, give overconfident return predictions, and fall victim to prompt-injection attacks hidden in external news feeds.

### Approach
Vektor operates as a zero-trust multi-agent AI equity research desk built on live Indian NSE market data (`yfinance` quotes, historical OHLCV, fundamentals, and public financial news feeds). Incoming documents are tagged by trust tier (Tier 1 official market/financial data, Tier 2 verified news, Tier 3 unverified social/RSS feeds) and screened by a deterministic Quarantine Firewall that strips prompt injections and isolates uncorroborated rumours before analysis. A Python quantitative module computes a baseline probability from momentum and volatility, followed by a structured debate across **Bull**, **Bear**, **Forensic Skeptic**, and **Judge** agents powered by `gemini-3.8-flash` (with Pydantic structured JSON outputs) that calibrates final probabilities using agent dissent scores and verifies every claim verbatim against source passages.

### Tech stack
Python, FastAPI, Pydantic, Google Gemini 3.8 Flash (`google-genai`), yfinance, HTML/CSS/JavaScript, Three.js, Web Speech API, Pytest, Vercel

## My contribution
As a solo participant, I designed, architected, built, tested, and deployed the entire Vektor platform end-to-end. I personally designed the zero-trust Quarantine Firewall and source-tier corroboration rules, implemented the deterministic quantitative base-rate engine and verbatim citation auditor, structured the 4-agent debate court with dissent-based probability calibration, engineered the risk-capped paper portfolio optimizer (12% single-stock cap, 25% sector cap, 15% cash floor, and -10% stress test) with SEBI-style step-up 2FA audit logging, and built the multilingual beginner UI with Three.js 3D visualizers and voice Q&A.

## What I learned
Separating deterministic Python math and security rules from LLM reasoning dramatically improved reliability, latency, and cost efficiency while keeping citation verification at 100%. I also learned how essential strict input sanitization and source-tier gating are for defending financial AI agents against prompt injections and viral rumours. If expanding Vektor next, I would add live broker sandbox webhooks and deeper historical backtesting across multi-year Indian market cycles.
