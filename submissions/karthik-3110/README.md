# VerityX – AI-Powered Indian Stock Market Research Platform

## Participant

- **Name:** Karthik Mudaliar
- **GitHub:** @Karthik-3110
- **Team:** Five_eleven
- **Teammates:** @sidd280806

## Project

- **Repository:** https://github.com/Karthik-3110/Verityx
- **Demo / video:** https://youtu.be/JR2wqAazV8g
- **Live application:** https://verityx-vcdg.onrender.com/

### Problem

Retail investors often find it difficult to make informed stock-market decisions because financial information is scattered across different platforms, company reports, news articles and social media. AI-generated research can also contain unsupported claims, unreliable information and misleading predictions that are difficult to verify. We wanted to make financial research more accessible, transparent and trustworthy through a system that not only analyses companies but also explains and verifies its findings.

### Approach

We built VerityX as an AI-powered research desk with five specialised agents: Research, Bullish, Bearish, Verification and Judge. Each agent has a separate responsibility, allowing the system to examine a company from different perspectives before producing a consolidated assessment.

Alongside the multi-agent system, we developed a quantitative forecasting engine that estimates the probability of a company outperforming the NIFTY 50 over the next 28 calendar days. It uses historical market data, feature engineering, regularised logistic regression and chronological walk-forward evaluation. Forecasts are stored with their input snapshots and evaluated using Brier scores when actual outcomes become available.

The Trust Centre connects generated claims with their supporting evidence and identifies partially supported, contradicted and unverified information. We also developed manipulation checks to handle misleading rumours and documents containing hidden prompt-injection instructions.

The Paper Portfolio provides a simulated trading environment with portfolio risk analysis, while the Market Shock Lab allows users and judges to introduce new information, rerun research and inspect how the system responds. All trading is simulated, with no real-money execution.

Market data is obtained through Yahoo Finance using `yfinance` for supported NSE-listed companies and the NIFTY 50 index (`^NSEI`). We also use publicly available company Investor Relations pages, Google News RSS and RBI RSS for relevant research information.

### Tech stack

- Frontend: React.js, Vite, JavaScript and Tailwind CSS.
- Backend: Python and FastAPI.
- AI: Google Gemini 2.5 Flash API.
- Multi-agent system: Research, Bullish, Bearish, Verification and Judge agents.
- Quantitative forecasting: Python, logistic regression, feature engineering and walk-forward backtesting.
- Forecast evaluation: Brier score, Brier Skill Score and probability calibration.
- Market data: Yahoo Finance (`yfinance`) and NSE stock symbols.
- Research sources: Public company Investor Relations pages, Google News RSS and RBI RSS.
- Database: SQLite.
- Deployment: Render.
- Development tools: Git, GitHub, Antigravity and ChatGPT.

## My contribution

My contribution focused on the overall development and technical direction of VerityX. I worked on shaping the multi-agent research workflow, integrating the frontend with the FastAPI backend, and developing the quantitative forecasting functionality. I also worked on evidence verification, prompt-injection handling, forecast evaluation and the Market Shock workflow. Throughout development, I was involved in debugging integration issues, improving the user experience, testing the system and preparing it for production deployment.

## What I learned

Building VerityX taught me that making an AI application useful is not just about generating answers; its outputs must also be supported by evidence and evaluated properly. I learned how to combine multiple AI agents with deterministic quantitative models, handle unreliable external information and prevent prompt injection from influencing research. I also gained practical experience with full-stack development, API integration, database management, deployment and production testing. Most importantly, I learned to treat uncertainty honestly rather than presenting an AI-generated prediction as a guaranteed result.
