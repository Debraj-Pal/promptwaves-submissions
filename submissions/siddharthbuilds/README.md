# InvestiAI
## Participant
- **Name:** Siddharth Krishna S
- **GitHub:** @siddharthbuilds
- **Team:** SAI Developers
- **Teammates:** @adhityarangaraj, @Irfan-IQ
## Project
- **Repository:** https://github.com/Irfan-IQ/investiAI
- **Demo / video:** https://www.youtube.com/watch?v=FIEOKa_2MOI
- **Live Application:** https://investi-ai-tau.vercel.app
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
## My contribution
My primary contributions were problem research, product design and user experience planning. I worked on the Figma design and helped determine how the different research features could be organised into an accessible application. I also participated in collaborative development and implementation discussions, helping the team refine the overall user workflow and translate our initial concept into a functional hackathon prototype.
## What I learned
This project helped me understand the importance of presenting complex financial and AI-generated information in a way that users can easily interpret. I learned that an effective AI application needs thoughtful product design in addition to technical functionality. In future iterations, I would focus on usability testing and improving how evidence, uncertainty and financial risks are communicated.
