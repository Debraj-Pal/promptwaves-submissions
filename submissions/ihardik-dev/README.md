# PromptWaves — AI Financial Research Desk

## Participant

- **Name:** Hardik Makkar
- **GitHub:** @ihardik-dev
- **Team:** Solo
- **Teammates:** None

## Project

- **Repository:** https://github.com/ihardik-dev/promptwaves-2026
- **Demo / video:** https://promptwaves-2026.streamlit.app/

### Problem

Equity research on NSE companies involves piecing together financial results, price history, and news from several sources. I wanted a research desk where a reader could trace an analyst's conclusions back to the underlying evidence, see what remained uncertain, and explore how a new event could affect a simulated portfolio.

### Approach

The Streamlit app searches NSE companies by name or ticker. It discovers exchange filings and extracts dated financial findings with citations to a page or table row. News headlines are treated as leads. Yahoo Finance price history provides the stock and NIFTY 50 inputs for a 20-session benchmark-relative forecast.

When the evidence packet has at least two distinct verified findings, three Gemini analysts argue the upside, downside, and risks. A judge weighs their arguments, identifies the strongest objection, and cites the evidence. The app checks citation IDs against the evidence packet before displaying the result.

The demo video shows the Gemini analyst debate for Tata Consultancy Services (`TCS`). To try it live, search for `TCS` and select **Analyst debate**. The [project README lists other supported companies](https://github.com/ihardik-dev/promptwaves-2026#gemini-analysis--supported-companies). Live results depend on filing evidence and Gemini availability.

The paper portfolio starts from an editable universe of 25 companies and allocates virtual capital using forecast probabilities and historical volatility. It applies a 15% position cap, a 30% sector cap, a 10% minimum cash reserve, and an 8% historical drawdown budget. The Market Shock flow shows how supported, verified events can change the forecast and allocations. Unverified claims leave the existing portfolio unchanged.

### Tech stack

Python, Streamlit, Google Gemini API, pandas, yfinance, pypdf, OCR, and unittest. The demo is hosted on Streamlit Community Cloud.

## My contribution

I developed this as a solo participant with assistance from OpenAI Codex. I defined the research workflow, chose the two-finding evidence requirement, and set the risk limits for the editable paper portfolio. I exercised the app with real NSE companies, investigated filing and debate failures during manual testing, and deployed the public demo.

## What I learned

Finding a filing and extracting usable evidence are separate problems. I saw instances where the exchange listed several PDFs but the parser could not confidently identify two usable findings, so the filing-level skip reasons mattered for debugging. I would next expand structured exchange results coverage and track evidence readiness across the default portfolio before running Gemini.
