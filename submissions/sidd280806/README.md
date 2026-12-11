
# VerityX – AI-Powered Indian Stock Market Research Platform

## Participant

- **Name:** Siddhi Patil
- **GitHub:** [@sidd280806](https://github.com/sidd280806)
- **Team:** Five_eleven
- **Teammates:** [@Karthik-3110](https://github.com/Karthik-3110)

## Project

- **Repository:** [VerityX](https://github.com/Karthik-3110/Verityx)
- **Demo / Video:** [Watch Demo](https://youtu.be/JR2wqAazV8g)
- **Live Application:** [VerityX](https://verityx-vcdg.onrender.com/)

### Problem

Retail investors often struggle to make informed stock-market decisions because financial information is scattered across different platforms, company reports, news articles and social media. Understanding this information and identifying unreliable sources can be difficult. We wanted to make financial research easier to access and understand while helping users identify unsupported claims, misleading information and potential risks.

### Approach

We developed VerityX as an AI-powered Indian stock-market research platform that combines a five-agent research system with quantitative forecasting and evidence verification.

The Research Agent gathers and analyses company information, while the Bullish and Bearish Agents examine opposing perspectives. The Verification Agent checks claims against available evidence, and the Judge Agent combines the findings into a final assessment.

VerityX also includes a quantitative forecasting engine that estimates the probability of a company outperforming the NIFTY 50 over the next 28 calendar days. Its Trust Centre displays evidence and verification results, while the Paper Portfolio allows users to practise simulated trading and monitor portfolio risks.

The Market Shock Lab lets judges introduce new information and rerun the analysis to test how the system responds to market events, misleading allegations and documents containing hidden instructions.

Market data is obtained through Yahoo Finance using `yfinance` for supported NSE-listed companies and the NIFTY 50. Additional research information is gathered from public company Investor Relations pages, Google News RSS and RBI RSS.

### Tech Stack

- **Frontend:** React.js, Vite, JavaScript and Tailwind CSS.
- **Backend:** Python and FastAPI.
- **AI Integration:** Google Gemini 2.5 Flash API.
- **AI Architecture:** Five specialised agents for research, bullish analysis, bearish analysis, verification and final judgement.
- **Quantitative Analysis:** Python, logistic regression, feature engineering and walk-forward backtesting.
- **Forecast Evaluation:** Brier score, Brier Skill Score and probability calibration.
- **Market Data:** Yahoo Finance (`yfinance`) and NIFTY 50 (`^NSEI`).
- **Research Sources:** Public company Investor Relations pages, Google News RSS and RBI RSS.
- **Database:** SQLite.
- **Deployment:** Render.
- **Development Tools:** Git, GitHub, Antigravity and ChatGPT.

## My Contribution

I was primarily responsible for the frontend development of VerityX. I worked on building the website interface using React.js, Vite and Tailwind CSS, focusing on creating a clean, responsive and user-friendly experience.

I contributed to developing the website pages, navigation, layouts and reusable UI components. I also worked on integrating the frontend with the FastAPI backend so that research reports, quantitative forecasts, portfolio information and verification results could be displayed properly.

I focused on maintaining a consistent visual design and presenting complex AI-generated financial information in a clear and understandable way.

## What I Learned

Working on VerityX helped me understand how to build a complete frontend for an AI-powered application and connect it with backend APIs.

I gained practical experience with React, component design, state management, responsive layouts and presenting dynamic data. I also learned how important usability and clear information presentation are when building applications that deal with complex financial data.

Most importantly, I learned how frontend and backend development work together to create a complete and useful product.
