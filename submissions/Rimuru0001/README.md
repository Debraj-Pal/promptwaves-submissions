# EXXA

## Participant
- **Name:** Abhijit Rai
- **GitHub:** @Rimuru0001
- **Team:** Kinetix
- **Teammates:** @Debartha-Saha-coder, @souhardyakarmakar, @RipperdocNiladri, @Debraj-Pal

## Project
- **Repository:** https://github.com/souhardyakarmakar/EXXA
- **Demo / video:** https://youtu.be/Lh9fZRCzYLI?si=4U2sxCPYsQuaOP7j

### Problem
Retail investors in India often struggle to make informed financial decisions due to misleading stock recommendations, market manipulation, unreliable news and fragmented financial information. Existing AI-powered financial tools may also generate inaccurate conclusions without sufficient evidence. EXXA addresses these challenges by combining evidence-backed equity research, quantitative analysis, manipulation detection and risk-aware paper trading within a unified platform.

### Approach
EXXA uses a multi-agent AI architecture powered by Google Gemini, supported by deterministic financial calculations and server-side verification mechanisms.

The system collects delayed market data from Yahoo Finance, financial disclosures from NSE and BSE, and information from financial news feeds.

The research pipeline consists of five major components:

-Market Data Ingestion: Collects financial information, historical stock prices, corporate filings and market news.

-Manipulation Shield: Detects malicious prompts, coordinated misinformation and prompt injection attempts across English, Hindi and Bengali.

-Multi-Agent Analysis: Bull, Bear and Quant-Skeptic agents evaluate competing market perspectives using structured prompts and a two-round debate.

-Evidence Verification: Validates quotations against source documents, calibrates probability forecasts and filters unsupported financial recommendations.

-Portfolio Risk Management: Provides a virtual ₹10,00,000 paper-trading portfolio with position-sizing controls, concentration limits and stress testing.

The quantitative engine calculates historical returns, volatility, beta, maximum drawdown and Value at Risk (VaR). The platform also includes a deterministic fallback mechanism that allows research demonstrations to continue when external APIs are unavailable.

### Tech stack

-Frontend: React 19, TypeScript, Tailwind CSS, Vite

-Backend: Node.js, Express.js

-Database: SQLite

-AI Model: Google Gemini API

-AI Architecture: Multi-agent reasoning and structured prompting

-Market Data: Yahoo Finance, NSE, BSE and financial news feeds

-State Management: Zustand

-UI Components: Radix UI

-Animation and Graphics: Framer Motion, WebGL 2, OGL

-Security: Argon2, Helmet, rate limiting, Zod

-Communication: REST APIs and Server-Sent Events (SSE)

-Deployment: Cloud-hosted Node.js server and Cloudflare

-Version Control: Git and GitHub

## My contribution
I contributed to the technical integration, deployment and presentation of EXXA. My responsibilities included working on server configuration, domain connectivity through Cloudflare and making the application accessible through a public website. I also contributed to exploring financial data providers and reviewing the platform's research capabilities, with a focus on delivering a functional, accessible and reliable hackathon submission alongside my teammate.

## What i learned
This hackathon helped me understand the challenges of developing and deploying an AI-powered financial research platform that depends on external data providers and language models. I learned the importance of reliable market data, evidence verification, secure API integration and fallback mechanisms in financial applications. Going forward, I would focus on expanding market coverage, improving forecast accuracy and strengthening the platform's real-time financial data integration.
