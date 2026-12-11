# InvestiAI

## Participant
- *Name:* Adhitya R
- *GitHub:* @adhityarangaraj
- *Team:* SAI Developers
- *Teammates:* @siddharthbuilds, @Irfan-IQ

## Project
- *Repository:* https://github.com/Irfan-IQ/investiAI
- *Demo / video:* https://www.youtube.com/watch?v=FIEOKa_2MOI
- *Live application:* https://investi-ai-tau.vercel.app

### Problem

Retail investors often struggle to make sense of the large volume of financial news, market data and company announcements available online. Misleading information and unsupported AI-generated recommendations make this process even harder. We wanted to build a platform that prioritises verifiable evidence and transparent reasoning over speculative predictions.

### Approach

InvestiAI is an evidence-driven financial research platform focused on Indian equities. It collects historical stock prices and NIFTY 50 data through yfinance, financial news through Google News RSS, and available company filings from official sources.

The backend processes this information through an evidence verification pipeline that identifies unreliable, duplicated and potentially malicious content. Bull, Bear and Quant AI agents independently analyse the retained evidence, followed by rebuttals and a Judge agent that consolidates their findings.

Role-specific prompts and structured responses help keep the AI analysis grounded in the available evidence. The application also includes statistical forecasting using historical base rates and logistic regression, deterministic paper portfolio allocation, risk analysis and a Market Shock Lab for evaluating hypothetical events.

The AI layer supports Gemini, OpenAI and Anthropic providers, with a labelled fallback mode for demonstrations without API keys.

### Tech stack

- Frontend: React, TypeScript, Vite
- Backend: Python, FastAPI, Pydantic
- Data processing and ML: Pandas, NumPy, scikit-learn
- AI: Gemini API and configurable LLM providers
- Data sources: yfinance, Google News RSS, official company filings
- Database: MongoDB
- Deployment: Vercel and Render

### My contribution

I contributed to the development and integration of the application, coordinating backend functionality with the frontend research workflow. I worked on application improvements, deployment of the frontend and backend using Vercel and Render, and preparing the project documentation and demonstration for the hackathon. I also used AI-assisted development tools to accelerate implementation and refinement of the project.

## What I learned

Building InvestiAI helped me understand how multiple backend services, external data providers and AI components can be brought together into a single application. I also learned about practical deployment challenges, API configuration and the importance of distinguishing demonstration data from actual research results. Going forward, I would focus on improving live-provider testing and the reliability of the deployed system.
