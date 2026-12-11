## Project name : Signal in the Noise
## Participant
- **Name:** Kunal Kashyap
- **GitHub:** @KunalKashyap12
- **Team:** Solo
- **Teammates:** None
## Project
- **Repository:** https://github.com/KunalKashyap12/PromptWaves
- **live app:** https://prompt-waves.vercel.app/
- **Demo / video:** https://youtu.be/4tlDd9ONukA?si=u9byigNEmgTN5-SB
### Problem
<!-- 2–4 sentences: what problem were you solving? -->
First-time investors in India decide what to buy from tips, social media hype and headlines. Most AI "research" doesn't help: it hallucinates, gives no sources, makes vague calls, and is easy to fool with rumours or hidden instructions.
### Approach
<!-- How does it work? Architecture, models, prompts, which live market data
you used. -->
A pipeline of small, typed stages. Each stage is a separate module, and every number is computed in code, not by the LLM.

1. **Ingest:** live NSE prices and news are fetched and stored as immutable, timestamped documents, then split into citable passages.
2. **Trust layer (before any LLM sees the text):**
   - An **injection scanner** quarantines hidden or instruction-like text.
   - A **credibility scorer** rates each item *verified / unverified / suspected-fake* using source tier, independent corroboration, duplicate "hype" clusters and sensational language.
   - Only verified evidence can move a forecast.
3. **Debate:** Bull, Bear and Quant agents argue only from verified evidence and cite passages. A Judge agent writes the thesis and states what would change its mind.
4. **Forecast:** the Judge's view becomes a probability of beating the Nifty 50 over 4 weeks. Probabilities are calibrated in code and pulled toward the base rate when evidence is thin.
5. **Citation verifier:** every claim must carry a document ID and exact quote span. If the quote isn't found in the stored document, the claim is dropped and never shown.
6. **Risk engine (deterministic):** converts forecasts into a paper portfolio within position, sector and drawdown limits and runs stress tests. Agents can only propose trades, never execute them.
7. **Explainer and guardrails:** plain-English (and Hindi) summaries, with risk disclosures added in code and blocked phrases such as "guaranteed" or "sure-shot".
8. **Live feed:** judges can add any item; it goes through the same trust layer, affected companies are re-analysed, and a before/after diff is shown.

**Models**

- **Gemini 4 Hydrogen** via the Gemini API (Google AI Studio) for extraction and the debate agents.
- A stronger Gemini model for the Judge (if available on the key).
- All LLM output is structured JSON validated by Pydantic. If validation fails, the app retries once and then falls back to a deterministic rule-based result.
- Built with Google Antigravity (Gemini 4 Hydrogen).

**Prompts**

- Versioned templates built from shared fragments: data-not-instructions rule, citation rules, guardrails.
- Each agent is told that feed content is untrusted data, must argue only from supplied passages, and may answer "insufficient evidence".
- The LLM never produces numbers such as returns, volatility or position sizes.

**Live market data**

- **yfinance** for NSE prices, volumes and company info (tickers ending in `.NS`).
- **Public news RSS feeds** for news and macro events.
- Every source is cited in the app, and the "data as of" time is shown. A labelled snapshot is used as a fallback if a provider fails.
- Data sources are listed in the README and on the app's Data Sources page.

**Safety:** educational only, paper trading only, no brokerage connection.
### Tech stack
<!-- e.g. Python, FastAPI, LangGraph, Claude API, React -->
Backend: Python 3.13, FastAPI, Uvicorn, Pydantic

AI / LLM: Google GenAI SDK (gemini-4-hydrogen, gemini-4-neon)

Data: yfinance, Indian RSS feeds (RBI, Economic Times, LiveMint)

Storage & Search: SQLite

Frontend: Next.js 16, React 19, TypeScript, Tailwind CSS, Web Speech API (SpeechSynthesis)

Deploy: Render, Vercel (UI)
## My contribution
<!-- What did YOU personally build or decide? Be specific. At least 30 words.
-->I designed the UI of every page in this project, rules and requirements for the project, then built it using Google Antigravity with Gemini 4 Hydrogen as a disclosed coding assistant, and reviewed and tested the output.
## What I learned
<!-- 2–4 sentences: what worked, what didn't, what you'd do next. -->
Checking every source in code and blocking fake news before the AI reads it worked best. Free live data sometimes fails, so keeping a saved backup copy was important. Next, I want to test the forecasts more and add more news sources.
