# SignalCourt

> Where Every Market Claim Stands Trial.

## Participant

- **Name:** Abhinav Chauhan
- **GitHub:** @ChauhanAbhinav2400
- **Team:** Solo
- **Teammates:** None

## Project

- **Repository:** https://github.com/ChauhanAbhinav2400/promptwaves
- **Demo / video:** https://signalcourt.onrender.com

### Problem

Retail investors are overwhelmed by conflicting financial opinions, market rumours, manipulated news, and AI-generated analysis that often lacks verifiable evidence. Traditional research tools provide information but rarely explain why a particular conclusion should be trusted. I wanted to build a financial research system where every claim is accountable, every forecast is measurable, and unverified information cannot silently influence financial decisions.

### Approach

SignalCourt is an autonomous, evidence-driven, multi-agent financial research platform inspired by the structure of a courtroom.

The system combines the following components:

- **Autonomous Research:** Retrieves Indian equity market data, historical prices, benchmark data, financial filings, news, and sentiment using BharatStock, IndianAPI, Tavily, SEC EDGAR, and independent source verification.

- **Multi-Agent Court:** Four independent analytical roles — Bull, Bear, Quant, and Forensic — examine verified evidence from different perspectives. Two rebuttal stages challenge opposing arguments before an AI Judge evaluates the findings.

- **Evidence Firewall:** Uses structured output validation, canonical financial evidence records, source attribution, and exact supporting passages to reject unsupported claims. External documents are treated as untrusted data rather than instructions.

- **Accountable Forecasting:** Estimates the probability of a stock outperforming the NIFTY 50 over 20 trading sessions using historical statistical observations and validated agent findings. Forecast commitments are versioned and hash-linked to preserve decision history.

- **Market Shock Arena:** Independently verifies incoming financial information, detects manipulated claims and prompt-injection attempts, and reanalyses existing forecasts when genuine evidence is admitted.

- **Risk-Managed Paper Portfolio:** Applies deterministic position limits, sector exposure constraints, minimum cash reserves, drawdown controls, and market stress testing.

- **AI Provider Routing:** Integrates Groq, OpenRouter, and Google Gemini through a resilient routing layer with token-budget scheduling, concurrency controls, caching, retries, and circuit breakers.

- **Beginner Mode:** Provides simplified financial explanations and Hindi language support to improve accessibility.

The frontend is built using React and TypeScript, while the Node.js and Express backend handles research orchestration, evidence validation, forecasting, and portfolio logic. MongoDB provides persistent storage, and Server-Sent Events stream research progress to the frontend.

SignalCourt is designed for educational research and paper trading, without executing real trades or promising financial returns.

### Tech stack

- Frontend: React, TypeScript, Vite, Tailwind CSS
- Backend: Node.js, Express.js, TypeScript
- Database: MongoDB, MongoDB Atlas
- AI: Groq, OpenAI GPT-OSS-120B, OpenRouter, Google Gemini
- Market Data: BharatStock API, IndianAPI
- Research: Tavily API, SEC EDGAR, RBI public disclosures
- Validation: Zod, structured AI outputs
- Communication: REST APIs, Server-Sent Events
- Testing: Vitest, Playwright
- Deployment: Docker, Render, GitHub

## My contribution

I conceptualised SignalCourt and designed its overall product and technical architecture, including the courtroom-inspired multi-agent research workflow, evidence verification pipeline, measurable forecasting mechanism, and risk-managed paper portfolio.

I directed the development of the frontend and backend, selected the AI and financial data providers, and designed the integration between research agents, evidence validation, forecast commitments, and persistent storage.

I also investigated production-specific challenges involving API rate limits, AI evidence-selection failures, reverse-proxy configuration, and Judge abstention. I guided targeted improvements to make the system more reliable without weakening its financial validation or security controls.

Additionally, I deployed the application using Docker and Render, configured production services, manually tested the hosted research workflow, and prepared the project demonstration and hackathon submission.

## What I learned

Building SignalCourt taught me that reliable AI systems require more than powerful language models — they need deterministic validation, structured evidence, transparent decisions, and resilient infrastructure. I learned how to orchestrate multiple AI roles within constrained API budgets while preserving financial accuracy and manipulation resistance. I also discovered that a valid AI response does not necessarily justify a financial forecast, and that uncertainty and legitimate abstention must be handled explicitly. Going forward, I would focus on broader historical evaluation, stronger probability calibration, and additional independent financial data sources.
