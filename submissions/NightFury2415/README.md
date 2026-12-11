# Signal Desk

## Participant

- **Name:** Dev Modi
- **GitHub:** @NightFury2415
- **Team:** Solo
- **Teammates:** None

## Project

- **Repository:** https://github.com/NightFury2415/signal-desk
- **Demo / video:** https://signal-desk-jzo2.onrender.com (live app); demo video: https://github.com/NightFury2415/signal-desk/blob/main/docs/Signal_Desk_Demo.mp4

### Problem

First-time retail investors in India decide from tips, hype and headlines, while most AI research tools hallucinate, give no sources, make vague calls and can be steered by planted rumours or hidden instructions. Signal Desk is an autonomous research desk that is sourced, calibrated and hard to fool, and it explains its output in plain language for a first-time investor. It is paper trading only and is research and education, not investment advice.

### Approach

The principle is that the LLM reads and writes, and code verifies. The desk ingests NSE corporate announcements and Yahoo Finance prices, volumes and headlines for 47 Nifty companies. Bull, Bear and Skeptic agents argue each company, and every claim must carry a document ID and a verbatim quote that a citation verifier checks against the source, dropping anything it cannot find. A trust screen ranks filings above news above social posts, quarantines hype and rumours until a high-trust source corroborates them, and rejects prompt-injection text (including obfuscated text using invisible or look-alike characters) before it reaches a model. A walk-forward model produces a calibrated probability of beating the index over 20 trading days, scored with the Brier score against a coin flip (0.2496 vs 0.25), and evidence can only nudge the odds by a capped amount. A risk-managed paper portfolio enforces 10% per position, 30% per sector, a 10% cash floor and a 15% drawdown budget with stress tests. Judges can add an item to the live feed and the desk screens it, re-runs the analysis and shows what changed. Summaries are available in English, Hindi, Tamil, Telugu, Bengali and Marathi. Market data: Yahoo Finance via yfinance and NSE India corporate announcements. Runtime LLM: Gemini 3.5 Flash Lite through its OpenAI-compatible endpoint, with a rule-based fallback.

### Tech stack

Python, FastAPI, pandas, numpy, yfinance, vanilla JavaScript, Gemini 3.5 Flash Lite, Docker, Render, pytest, GitHub Actions. Built with Claude (Anthropic) as an AI coding assistant, as declared in the repository README.

## My contribution

I led this project solo from idea to deployment. I set the direction and the guiding rule (the LLM reads and writes, code verifies), approved the design, the data sources (NSE filings and Yahoo Finance) and the risk limits, and picked and tested the Gemini model. I used Claude (Anthropic) as an AI coding assistant to write the code from my instructions, and I disclose this in my repository README. Hands-on, I ran and reviewed the test suite, regenerated the live market data, committed and pushed every change, deployed and configured the service on Render with its API key and environment, and directed the live testing of the deployed site (shock cases, citation checks, rate limits, languages), the demo video and the screenshots. I made the Hack2Skill submission and the Devfolio project.

## What I learned

Making the model's output untrusted by default, with citations checked in code, made the system far more reliable than prompting alone, and obfuscated injections taught me to normalise text before screening. A calibrated forecast that honestly sits close to a coin flip is better than inflated confidence. Free-tier rate limits and cold starts shaped the design, so caching, parallel agents and a clean rule-based fallback mattered. Next I would add a persistent store and stronger evaluation against sealed outcomes.
