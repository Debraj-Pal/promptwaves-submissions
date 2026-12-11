# SignalDesk Nexus

## Participant
- **Name:** Yash Kerkar
- **GitHub:** @YashKerkarTech04
- **Team:** Solo
- **Teammates:** None

## Project
- **Repository:** https://github.com/YashKerkarTech04/signaldesk
- **Demo / video:** https://youtu.be/UcDrZUe-w1U?si=roJcbtFYnKzwO41f

### Problem
First-time investors in India decide from tips, social media hype and headlines, and most AI research tools hallucinate numbers, give no sources, make vague calls, and are easy to fool with planted rumours or hidden instructions. I wanted an AI research desk that is sourced, gives testable probabilities, and resists manipulation.

### Approach
SignalDesk Nexus runs four AI agents. Bull, Bear and Risk analyse a company independently, then a Judge agent weighs only the verified evidence and commits to a forecast, for example "58% chance to outperform the Nifty 50 over 28 days". Every claim must quote a passage that really exists in its source; unsupported claims are dropped before the Judge sees them. A manipulation filter quarantines rumours, unverified sources, serious allegations from unofficial sources, and prompt-injection text before any agent reads it. The forecast feeds a paper portfolio with position, sector and drawdown limits and stress tests (rate hike, market fall, oil spike). Judges can add a news item live and re-run the analysis, and the Judge explains what changed. The summary is available in English and Hindi, with a Listen button. Live prices come from Yahoo Finance's public chart endpoint. The company documents used for citations are synthetic samples I made for the demo and are labelled as such. Models: Gemini (gemini-3.5-flash-lite for the agents, gemini-3.5-flash for the Judge) with automatic failover to Groq (openai/gpt-oss-20b and openai/gpt-oss-120b), then a rule-based fallback so the app never crashes.

### Tech stack
Next.js (React, TypeScript, Tailwind), Node.js + Express, Google Gemini API, Groq API, Yahoo Finance data, Node test runner, deployed on Render. Built using free tiers only.

## My contribution
I worked solo. I defined the concept and the four-agent architecture, and decided the rules that make it trustworthy: claims must quote real passages, the Judge only sees verified evidence, and manipulation is filtered before the agents read anything. I chose the free-tier stack and set up the Gemini and Groq keys, then added Groq as a failover after Gemini returned overload errors during testing. I ran and tested the whole system myself, including the real shock, fake fraud rumour and poisoned document scenarios, and fixed problems I found along the way. I integrated a UI I designed with v0 into the backend, deployed it on Render, recorded the demo video, and wrote the project documentation. I used AI coding assistants (Claude, ChatGPT and v0) to help write code, and this is disclosed in the repository README.

## What I learned
Free AI APIs get overloaded, so a single provider is a risk; failover between two providers and a fallback mode made the demo reliable. Checking that a quoted passage exists in a source proves it was cited, but not that the claim is a fair reading of it, so citation checks need a human eye. My manipulation filter is a rule-based heuristic and not a real fact-checker. Next I would connect real exchange filings, require corroboration from several independent sources, and store research sessions in a database.
