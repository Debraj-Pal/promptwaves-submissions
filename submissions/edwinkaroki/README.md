# PromptWaves Signal Desk

## Participant
- **Name:** Edwin Karoki
- **GitHub:** @edwinkaroki
- **Team:** PromptWaves Signal Desk
- **Teammates:** @Juniormaina, @CHIZYDIGITALS

## Project
- **Repository:** https://github.com/CHIZYDIGITALS/-promptwaves-signal-desk
- **Demo / video:** https://promptwaves-signal-desk.vercel.app/

### Problem
Financial research is spread across market prices, company news, and filings, while forecasts can be difficult to verify. We wanted users to compare competing views and trace conclusions back to evidence, with simulated trading clearly separated from real money.

### Approach
Signal Desk combines live NSE market data with a research feed whose items are treated as untrusted until checked. A Gemini-powered Bull, Bear, and Risk analysis is reviewed by a Judge that produces a structured probability forecast, supporting evidence, citations, and invalidators. The React dashboard presents the evidence and debate alongside the forecast and a paper portfolio.

### Tech stack
TypeScript, React, Vite, NestJS, Gemini API, Yahoo Finance chart API, and Zod.

## My contribution
I led backend integration: I designed the NestJS API structure and contracts, implemented market quote/history, feed, research-run, and paper-portfolio endpoints, and connected the analyzer to the research-run lifecycle with benchmark-aware forecasts. I configured the backend deployment on Render, kept the Gemini key in server-side environment settings, and connected the Vercel frontend to the deployed API. I also coordinated the API contract across the frontend and AI work and checked the live integration.

## What I learned
I learned to treat agent orchestration as a backend contract: define each agent’s role, validate structured outputs, check evidence before synthesis, and expose run status clearly. Coordinating the frontend, backend, and AI work also showed me why agreeing on API routes early and testing the hosted app end to end prevents integration surprises. Next, I’d explore LangGraph to make workflow state and agent handoffs more explicit, and add persistent storage and end-to-end test coverage.
