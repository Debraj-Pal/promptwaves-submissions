# PromptWaves Signal Desk

## Participant

- **Name:** Junior Maina
- **GitHub:** @Juniormaina
- **Team:** The Saints
- **Teammates:** @edwinkaroki, @CHIZYDIGITALS

## Project

- **Repository:** https://github.com/CHIZYDIGITALS/-promptwaves-signal-desk
- **Demo / video:** https://promptwaves-signal-desk.vercel.app/

### Problem

Indian retail investors face a flood of tips, rumours and promotional posts, and it is hard to tell which claims are backed by evidence. A single confident AI answer can make this worse by inventing facts or following instructions hidden in a document. Signal Desk is a research and education tool that argues both sides, shows its sources and states uncertainty.

### Approach

A React dashboard calls a NestJS API. Evidence first passes a rule-based guard that quarantines prompt injection, hype and uncorroborated posts before any model sees them. Bull, Bear and Risk agents then argue in parallel and rebut each other. Code checks that each cited quote appears in its source and drops claims that fail. A Judge agent returns a probability and interval that the stock beats the benchmark, with drivers and invalidators. Models: Gemini (gemini-3.8-flash by default) with Cohere as fallback. Market data comes from the Yahoo Finance chart API for NSE symbols. A paper portfolio enforces position and sector limits and runs stress tests.

### Tech stack

TypeScript, NestJS, React, Vite, Tailwind CSS, Zod, Google Gemini API, Cohere API, Yahoo Finance chart API, Vitest, GitHub Actions, Vercel, Render

## My contribution

I built the AI research pipeline and connected it to the backend: the rule-based guard layer, the Bull, Bear and Risk debate with rebuttals, citation verification, the Judge step, and Gemini and Cohere provider handling. I passed the benchmark symbol through to the forecast, added server tests and a CI workflow, added caching and memory limits, fixed lint and build errors, expanded the README and added the Vercel configuration.

## What I learned

Checking citations and screening documents in code is more dependable than asking a model to police itself. A strict trust rule also has a cost: user-submitted items stay untrusted, and verified filing and news ingestion is not yet connected. That is what I would build next.
