# VERIDICT

## Participant
- **Name:** Oishi Paul
- **GitHub:** @oishipaul45-engineer
- **Team:** Solo
- **Teammates:** None

## Project
- **Repository:** https://github.com/oishipaul45-engineer/VERIDICT
- **Demo / video:** https://youtu.be/Kv43iPEkUgw

### Problem
Financial information is scattered across market websites, company filings, news, and social media, making it difficult to separate trustworthy evidence from misleading claims. AI-generated market analysis can sound convincing even when its quotations or conclusions are unsupported. VERIDICT brings evidence checking, competing AI perspectives, probabilistic forecasting, and risk research into one workspace to help people make more informed assessments.

### Approach
VERIDICT has a JavaScript, HTML, and CSS web interface backed by Python FastAPI and SQLite. It retrieves historical and refreshed prices for Indian equities and the NIFTY 50 benchmark through Yahoo Finance chart data, uses official NSE corporate PDFs as documentary sources, and incorporates Google News RSS headlines as explicitly unverified reports. Evidence DNA traces citations to PDF passages and verifies document integrity; Sentinel screens suspicious content and potential prompt injection. A Gemini-powered Tribunal prompts Bull, Bear, and Forensic agents to present competing evidence-based interpretations across two rounds before a Judge assesses their findings. Forecast research uses scikit-learn and LightGBM, chronological validation, benchmark comparisons, and cautious abstention; ShockLab and Portfolio provide hypothetical stress and allocation analysis. It does not execute trades or guarantee returns.

### Tech stack
Python, FastAPI, JavaScript, HTML, CSS, SQLite, Google Gemini API, scikit-learn, LightGBM, NumPy, HTTPX, Yahoo Finance chart data, NSE corporate filings, Google News RSS, pytest, Playwright, GitHub Actions, Render.

## My contribution
I designed VERIDICT's interface and planned its eight research instruments. I developed and integrated the frontend and backend workflows with AI-assisted coding, including financial document retrieval, citation checking, the multi-agent Tribunal, prompt-injection defenses, market research, and risk analysis. I evaluated forecasting models against chronological baselines, decided not to promote weaker experimental models, improved accessibility, and used automated regression testing to check reliability.

## What I learned
Building a useful financial AI system requires traceable evidence, cautious reasoning, and transparent uncertainty rather than just attractive predictions. Multi-agent discussion and quotation verification were useful, but several forecasting experiments failed to beat simple baselines consistently. I kept those weaker models out of production and would next prioritize point-in-time financial fundamentals, independent prospective validation, and stronger real-world evidence evaluation.
