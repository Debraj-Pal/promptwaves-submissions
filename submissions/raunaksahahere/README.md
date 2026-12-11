# StockSabha

## Participant
- **Name:** Raunak Saha
- **GitHub:** @raunaksahahere
- **Team:** Solo
- **Teammates:** Raunak Saha

## Project
- **Repository:** https://github.com/raunaksahahere/stocksabha
- **Demo / Live app:** https://stocksabha.vercel.app/
- **Demo video:** https://youtu.be/KhjYrA1MIyA
- **API documentation:** https://stocksabha-api.onrender.com/docs

### Problem

First-time retail investors in India often struggle to analyse stocks because financial information, market news, technical indicators, and company fundamentals are scattered across different platforms. Existing AI-based stock tools can also generate misleading predictions without providing verifiable evidence or explaining the risks involved. There is a need for a transparent research platform that helps beginners understand the market without presenting uncertain predictions as guaranteed outcomes.

### Approach

StockSabha uses a multi-agent AI architecture designed around a nine-seat investment committee called the Sabha. Seven AI advisors analyse stocks from different perspectives, including fundamental analysis, technical indicators, forensic accounting, macroeconomics, news, risk management, and portfolio management. A weighted voting system produces the committee's resolution.

The system processes public NSE market data, company fundamentals, RBI and SEBI releases, and financial news. A security guard screens incoming information for manipulation, misinformation, and prompt injection before it reaches the AI agents. Every claim is verified against source passages and accompanied by citations. Forecasts are calculated using historical base rates and calibrated probabilities rather than unrestricted AI predictions. A risk-managed paper portfolio, market shock simulator, and English/Hindi explanations complete the research experience.

### Tech stack

- **Backend:** Python 3.12, FastAPI, Pydantic
- **Frontend:** React 19, TypeScript, Vite
- **AI/LLM:** Qwen3-4B, Groq API, Ollama
- **ML:** Scikit-learn, Logistic Regression, Platt Calibration
- **Data processing:** Pandas, NumPy, BM25
- **Market data:** Yahoo Finance, NSE, RBI, SEBI, World Bank
- **Testing:** Pytest, Vitest, Playwright, axe-core
- **Deployment:** Vercel, Render

## My contribution

I designed and developed StockSabha as an autonomous multi-agent stock research platform. My work involved defining the nine-seat investment committee architecture, implementing the research and forecasting pipeline, developing the prompt-injection and misinformation detection system, and building evidence-based citation verification. I also worked on the risk-managed paper portfolio, market shock simulation, AI integration, frontend experience, and testing infrastructure. Claude Code was used as the AI coding assistant under my direction and review.

## What I learned

I learned that building a reliable financial AI system requires more than connecting an LLM to market data. Evidence verification, prompt-injection protection, probability calibration, and risk management are essential for preventing misleading outputs. One important finding from the project's walk-forward evaluation was that the tested price-based models did not demonstrate a predictive advantage over the historical base rate. This reinforced the importance of honest evaluation, reproducibility, and communicating uncertainty rather than inventing predictive accuracy.
