# SignalDesk

## Participant
- **Name:** Himanshu
- **GitHub:** @Himanshu-2005-code
- **Team:** Solo
- **Teammates:** None

## Project
- **Repository:** https://github.com/Himanshu-2005-code/signal-desk
- **Demo / video:** https://www.youtube.com/watch?v=YWwBbf2r-yA

### Problem
First-time Indian investors decide what to buy from tips, social-media hype and headlines, while most AI "research" hallucinates, cites nothing, and is easily steered by planted rumours. SignalDesk is an autonomous research desk for NSE stocks that aims to be right, sourced, and hard to fool.

### Approach
Five agents — Researcher, Bull, Bear, Skeptic and Judge — run over live Yahoo Finance data. A manipulation guard screens every source before the model sees it, quarantining hype, unverified rumours, coordinated copies and prompt-injections. A citation checker drops any claim that doesn't match its source word-for-word. The Judge commits to a calibrated probability (clamped 0.2-0.8); an Explainer writes it in plain English or Hindi with read-aloud; and a risk-managed paper portfolio applies position, sector and cash limits with five stress scenarios. Every AI step has a cited rule-based fallback, so it never fabricates and stays reliable when the model is busy.

### Tech stack
Next.js 16, React 19, TypeScript (strict), Google Gemini (@google/genai), yahoo-finance2, Zod, Vitest, Vercel, Docker.

## My contribution
I built the entire project solo: the multi-agent orchestration, the manipulation guard (injection/hype/coordination detection), the word-for-word citation checker, the calibrated-probability judge, the risk-managed paper portfolio with stress tests, the NDJSON streaming UI with English and Hindi explanations and read-aloud, the Gemini client with model discovery and failover plus a cited rule-based fallback for every step, and the full test suite (94 tests, ~99% coverage), CI quality gates, Dockerfile and deployment.

## What I learned
The hardest part was trust under pressure - stopping the desk from fabricating or being steered by planted inputs. Guarding sources before the model and dropping unsourced claims after it made the biggest difference. When Gemini was overloaded (503s) the app timed out mid-stream, so I added a fail-fast budget that always falls back to cited rules. Next I would add more live data sources and tighten latency.
