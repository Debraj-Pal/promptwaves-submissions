# ThesisGuard

## Participant
**Name:** Shaghaf
**GitHub:** @nonfrictionalsurface
**Team:** Solo
**Teammates:** None

## Project
**Repository:** https://github.com/nonfrictionalsurface/ThesisGuard
**Demo / video:** https://youtu.be/YrRtoLQnPts (Live App: https://thesis-guard-gamma.vercel.app/)

### Problem
First-time retail investors in India frequently make equity decisions from social media tips, market hype, and unverified headlines, while institutional desks rely on dedicated research teams. Standard LLM summaries cannot safely bridge this gap because they hallucinate financial arithmetic, invent source URLs, express false certainty, and panic-sell when exposed to planted rumours or hidden prompt injections.

### Approach
ThesisGuard is an autonomous, citation-locked, manipulation-resistant equity research desk and paper portfolio engine built on live Indian market data (`^NSEI` and 12 NIFTY 50 tickers via Yahoo Finance `adjclose`). Pure TypeScript calculates deterministic quantitative priors (`[0.30, 0.70]`) before a 3-hop parallel multi-agent debate (Bull Analyst, Bear Analyst, Risk Auditor, and Chief Judge powered by NVIDIA NIM `nvidia/nemotron-3.5-bolt-e4b`) applies a bounded qualitative delta (`[-0.20, +0.20]`, clamped to `[0.05, 0.95]`). Every claim passes a deterministic substring and numeric fidelity verifier against indexed Q3 filing chunks with server-hydrated PDF URLs, while a 4-stage manipulation firewall quarantines prompt injections and unverified rumours with `0.00%` portfolio weight drift and a deterministic allocator enforces `12%` stock caps, `25%` sector caps, and a `-10%` drawdown circuit breaker on a virtual ₹10,00,000 portfolio.

### Tech stack
Next.js 15, TypeScript, React, Zod, NVIDIA NIM (`nvidia/nemotron-3.5-bolt-e4b`), Yahoo Finance (`yahoo-finance2`), Vercel

## My contribution
As the solo creator of ThesisGuard, I designed and built the entire end-to-end system: the deterministic `adjclose` quantitative baseline and calibration engine, the 3-hop parallel multi-agent debate pipeline with verbatim chunk-ID citation locking, the 4-stage content-driven manipulation firewall and live Market Shock console (`/shock` and `/quarantine`), the integer whole-share water-filling portfolio allocator with a `-10%` drawdown circuit breaker (`/portfolio`), the isolated `.NS` ticker sandbox (`/sandbox`), the interactive SVG telemetry charts (`TelemetryCharts`), and the beginner-friendly Investor Mode with SEBI compliance linting and Web Speech voice readout.

## What I learned
Separating deterministic arithmetic and risk rules from LLM reasoning proved essential—forcing agents to emit only chunk IDs and verbatim quotes helped prevent fabricated URLs and numeric drift while keeping runtime cost at $0.00. Building the manipulation firewall also showed that content-based credibility triage must run before agent inference and fail closed on ambiguous rumours rather than trusting caller metadata. Next, I plan to expand Tier-1 filing chunk coverage across the full NIFTY 50 and add scheduled automated NSE daily close ingestion.
