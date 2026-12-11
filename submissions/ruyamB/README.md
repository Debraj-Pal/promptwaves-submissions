# Signal

## Participant

- **Name:** Ruyam Bhattacharjee
- **GitHub:** @ruyamB
- **Team:** pnpm_build
- **Teammates:** @casualGamer-dev, @koustavx08

## Project

- **Repository:** https://github.com/ruyamB/pnpm-signal
- **Demo / video:** https://youtu.be/eapXcQzd_2E (live app: https://signal-bbzp.onrender.com)

### Problem

First-time investors in India decide from tips, hype and headlines, and an AI that reads those can be fooled by them. Signal is a research desk for NSE stocks that shows the source behind every claim, keeps unverified or poisoned news out, and says plainly how uncertain it is. Paper trading only.

### Approach

News and filings are scanned for injected instructions, then a quarantined model with no tools extracts structured facts. Code checks each quote against its source and stores documents in a hash-chained ledger with Merkle proofs. Bull, bear and risk agents argue from checked evidence, and code limits how far news can move the probability. Our walk-forward backtest found no reliable forecasting edge, and the app says so. Paper bets are signed in the browser with ML-DSA-65 (pq-crystals Dilithium) after the user's consent and verified by the server, which signs a receipt. Forecasts are signed too, and a tip checker compares a forwarded message with verified news. Data: yfinance prices and RSS from Google News, RBI, SEBI and business press. Model: MiniMax M3.1 Flash on NVIDIA NIM.

### Tech stack

Python, FastAPI, SQLite, Rust, C (Dilithium, compiled to WebAssembly), scikit-learn, React, TypeScript, Vite, NVIDIA NIM, Docker, Render.

## My contribution

I led the product direction and made the key calls: post-quantum signing with a well-known algorithm, real signatures only, user consent before any trade bet is signed, server-side validation, and making signing the front of the landing page. I handled the repository, deployment on Render and its keys.

## What I learned

Letting code, not the model, decide what counts as evidence made the system much harder to fool. Testing the forecasts honestly showed no real edge, so we built the product around verifiable sources instead of predictions. Next we would read full exchange filings rather than headlines and keep signed records in durable storage.
