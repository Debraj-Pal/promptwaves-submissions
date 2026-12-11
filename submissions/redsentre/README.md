# PharosLens

## Participant
**Name:** Christopher Wilson
**GitHub:** @redsentre
**Team:** Solo
**Teammates:** None

## Project
**Repository:** https://github.com/redsentre/pharoslens_desk
**Demo / video:** https://drive.google.com/drive/folders/1HllrbbXHErH4DNxyt8dhQrPZId7cVvqV?usp=drive_link

### Problem
Retail investors in India often make decisions based on unverified WhatsApp forwards, social media rumours, and sensationalized headlines rather than primary regulatory filings. Standard AI research assistants easily hallucinate financial figures, fabricate sources, or fall prey to hidden prompt-injection attacks embedded inside pasted text and links.

### Approach
PharosLens is a zero-trust institutional Indian equity research desk deployed on Google Cloud Run (`https://pharoslens-desk-969885394254.asia-south1.run.app`). Every incoming market item starts untrusted at `TIER_3_SOCIAL`, passes through a multi-layer prompt-injection guard (`beacon_guard`) that inspects decoded URLs and text, and checks domain allowlists (`rbi.org.in`, `sebi.gov.in`, `bseindia.com`, `nseindia.com`) plus strict `0.01` numeric tolerance before admission. Verified claims are debated in parallel by Bull and Bear agents (`llama-3.3-70b-versatile` via Groq) followed by Skeptic and Judge synthesis, updating deterministic 4-week forecasts and rebalancing a 5-stock NSE paper portfolio (`yfinance` live quotes) under 25% single-stock, 40% sector, and 10% max-drawdown caps, complete with server-side SVG charts and deterministic Hinglish receipts.

### Tech stack
Python, FastAPI, Groq API (Llama 3.3 70B), yfinance, HTML/CSS/JavaScript, Server-Side SVG, Web Speech API, Docker, Google Cloud Run, Pytest

## My contribution
As a solo participant, I designed, built, tested, and deployed the project myself. The entire process was a really fun and learning opportunity for me, especially as this was my first solo participation. I used multiple AI agents to help with the project architecture. As someone who's been interested in learning about stocks and gain financial literacy, this project is definitely something I'd appreciate existing for people as well as myself. I'm glad to be able to be part of this hackathon.

## What I learned
Different ways of project planning, managing my time across timelines as well as working as a solo team definitely helped me grow as someone really intrigued by engineering. This has also taught me how to work with various agents, context switching, testing, planning and executing and prompting. Designing fail-closed verification gates taught me that preventing false provenance such as rejecting mismatched macro directions or unverified claims paired with root official URLs is just as critical as catching explicit prompt injections. Moving deterministic financial math, portfolio risk caps, and SVG chart rendering completely outside the LLM eliminated numeric hallucinations has also been a good call since I don't trust LLMs with numbers completely.
