# Pulse Intraday

## Participant

- **Name:** Ishita Baidya
- **GitHub:** @Ishitabaidya08
- **Team:** Pulse Intraday
- **Teammates:** @Raunakdeploys, @sohomb52-hue, @Prantika-Saha

## Project

- **Repository:** https://github.com/Raunakdeploys/Pulse-intraday
- **Demo / video:** https://youtu.be/mrclG8Z7_L0

### Problem

Retail investors often struggle to distinguish reliable financial information from market hype, misleading news and conflicting opinions. Analysing a stock requires checking multiple data sources, understanding technical and fundamental indicators, and evaluating risks. Pulse Intraday aims to bring these research tasks together in one evidence-driven platform.

### Approach

Pulse Intraday uses a multi-agent AI research pipeline to analyse market data, company fundamentals, technical indicators and financial news. Specialised agents examine different aspects of a stock, while Bull and Bear analysis challenge opposing viewpoints. An independent Judge evaluates their findings, supported by evidence verification and risk analysis. The platform also generates four-week benchmark-outperformance forecasts and paper-portfolio insights. We used Google AI Studio to experiment with prompts and Gemini model behaviour, alongside Gemini and NVIDIA model integrations in our AI pipeline.

### Tech stack

- **Frontend:** React.js, JavaScript, Tailwind CSS
- **Backend:** Node.js
- **Quantitative analysis:** Python
- **Database:** Supabase / PostgreSQL
- **AI models and integrations:** Gemini, NVIDIA model integrations, FreeLLMAPI
- **AI development and experimentation:** Google AI Studio
- **Architecture:** Multi-agent research pipeline, evidence verification, forecasting and paper-portfolio risk analysis

## My contribution
I worked across the core technical pipeline and final presentation of the project. Specifically, I designed and refined the end-to-end multi-agent workflow and decision algorithms, handled AI model integration for reliable reasoning and output generation, cleaned and structured the codebase for maintainability, debugged execution and state-handoff issues across live runs, and produced the final walkthrough demo video for judging.

## What I learned

Designing a clear multi-agent workflow and deterministic guardrails before scaling AI integration made the system far more reliable under live market scenarios. Debugging state handoffs and cleaning up the codebase early prevented subtle edge-case failures when recording the final demo. Next, I would add automated regression tests for shock events and prompt injections, and further optimize response latency across agent steps.
