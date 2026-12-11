# InvestiAI

## Participant
- **Name:** Irfan Ul Haq N
- **GitHub:** @Irfan-IQ
- **Team:** SAI Developers
- **Teammates:** @adhityarangaraj, @siddharthbuilds

## Project
- **Repository:** https://github.com/Irfan-IQ/investiAI
- **Demo / video:** https://www.youtube.com/watch?v=FIEOKa_2MOI
- **Live application:** https://investi-ai-tau.vercel.app

### Problem

Retail investors often struggle to make sense of the large volume of financial news, market data and company announcements available online. Misleading information and unsupported AI-generated recommendations make this process even harder. We wanted to build a platform that prioritises verifiable evidence and transparent reasoning over speculative predictions.



### Approach

InvestiAI is an evidence-driven financial research platform focused on Indian equities. It collects historical stock prices and NIFTY 50 data through yfinance, financial news through Google News RSS, and available company filings from official sources.

The backend processes this information through an evidence verification pipeline that identifies unreliable, duplicated and potentially malicious content. Bull, Bear and Quant AI agents independently analyse the retained evidence, followed by rebuttals and a Judge agent that consolidates their findings.

Role-specific prompts and structured responses help keep the AI analysis grounded in the available evidence. The application also includes statistical forecasting using historical base rates and logistic regression, deterministic paper portfolio allocation, risk analysis and a Market Shock Lab for evaluating hypothetical events.

The AI layer supports Gemini, OpenAI and Anthropic providers, with a labelled fallback mode for demonstrations without API keys.


### Tech stack

•⁠  ⁠Frontend: React, TypeScript, Vite
•⁠  ⁠Backend: Python, FastAPI, Pydantic
•⁠  ⁠Data processing and ML: Pandas, NumPy, scikit-learn
•⁠  ⁠AI: Gemini API and configurable LLM providers
•⁠  ⁠Data sources: yfinance, Google News RSS, official company filings
•⁠  ⁠Database: MongoDB
•⁠  ⁠Deployment: Vercel and Render

## My contribution

I contributed to the AI-assisted development of the application, particularly the planning and refinement of its AI research workflow. My work involved exploring how specialised analyst roles, structured prompts and evidence-backed reasoning could be combined to generate more balanced financial analysis. I also collaborated with the team on integrating the AI functionality into the broader application and refining the overall research experience.

## What I learned

Working on InvestiAI helped me understand how multi-agent systems can provide different perspectives on the same information instead of relying on a single AI-generated response. I also learned about the importance of evidence grounding, structured outputs and managing external API limitations. In future iterations, I would focus on evaluating agent accuracy and improving the reliability of the AI workflow using a larger set of real-world financial scenarios.