# AI Research Desk: signal in the noise

## Participant
- **Name:** Antonio Figueiredo
- **GitHub:** @anvrfi
- **Team:** Solo
- **Teammates:** None

## Project
- **Repository:** https://github.com/anvrfi/ai-research-desk
- **Demo / video:**
  - **Live demo:** https://ai-research-desk-k4yx.onrender.com (live demo may require cold start if not used, so the first load after inactive period may take about a 30 seconds to load)
  - **Demo video:** [Watch on Google Drive](https://drive.google.com/file/d/1odRO_K0Q7ony02hxyTASW6CrQXNqqz_W/view?usp=sharing)

### Problem
Retail/First Time investors in India get market "research" from feeds full of rumours, hype, coordinated PUMP and DUMP campaigns and, more and more, AI-generated text written to manipulate both people and AI tools, and due to this people take decisions based on manipulated data and lose their investment. An LLM that summarises this manipulated feed then repeats the same noise with confidence. I wanted to build a research desk for NSE stocks that is right, cites a source for every claim and is hard to fool, and that explains its view in plain language to a first-time investor in their own language.

### Approach
- **Live data:** `market` pulls NSE quotes, NIFTY 50 history, returns, volatility, beta, drawdown, fundamentals and news from Yahoo Finance (via `yahoo-finance2`), plus Google News RSS as a backup. Every number becomes a numbered, citable passage.
- **Guard first:** before any agent sees a document, `guard` strips hidden HTML and zero-width text. It then detects prompt injection (regex plus an LLM screen for paraphrases), sorts sources into trust tiers by domain, catches spoofed publishers, hype language and near-duplicate coordinated campaigns, and requires corroboration for extraordinary allegations. Only verified documents reach the agents. The rest are shown with the reason they were kept out.

  ![Feed and verification: a fake fraud claim from a Telegram channel is marked unverified and kept out of research](assets/05-desktop-feed-held-out.png)

- **Cited facts:** an analyst agent extracts atomic facts with passage ids. A citation verifier rejects a fact if its source isn't verified, if any number in it is missing from the passage, or if the wording doesn't match.

  ![Citation audit for a run, with the verified facts table and each fact's source passage](assets/04-desktop-sources-verification.png)

  ![Clicking a fact chip opens the exact source passage and link](assets/03-desktop-citation-source.png)

- **Debate and judge:** Bull, Bear and Risk Skeptic agents debate over two rounds, and every argument must reference surviving fact ids. A Judge agent then commits to one testable forecast: "Will X beat the NIFTY 50 over the next 4 weeks?", with a probability, a resolution date and a starting price. It is anchored on the ~50% base rate and a quant baseline.

  ![The judge's forecast: probability of beating the NIFTY 50 in 4 weeks, with drivers and risks](assets/01-desktop-forecast.png)

  ![Agent debate: Bull, Bear and Risk Skeptic arguments with fact references](assets/02-desktop-debate.png)

- **Risk:** a paper-only portfolio uses quarter-Kelly sizing with position, sector, cash and drawdown limits, stress tests (RBI +100bp, NIFTY −10%/−20%, sector and single-name shocks) and 1-day 95% VaR.

  ![Paper portfolio with limit checks, stress tests and VaR](assets/07-desktop-paper-portfolio.png)

- **Explain:** an explainer agent writes plain English, a Hindi summary and a glossary. Voice read-outs cover 10 Indian languages through Gnani Vachana TTS. A translation is rejected if it changes or invents a number.

  ![Explain simply tab with the plain-English summary and voice read-out in 10 Indian languages](assets/06-desktop-explain-voice.png)

- **Mobile-first UI:** the same desk works on a phone.

  <img src="assets/08-mobile-forecast.png" alt="Forecast on mobile" width="260"> <img src="assets/09-mobile-explain-voice.png" alt="Explain and voice on mobile" width="260"> <img src="assets/10-mobile-citation-sheet.png" alt="Citation source sheet on mobile" width="260">

- **Prompts:** every agent's system prompt treats source text as data inside `<untrusted_document>` tags. All outputs are structured JSON, and effort is set per agent (low for the screener, analyst and explainer, medium for the debaters, high for the judge) to keep cost down.
- **Market Shock:** judges can add any item to the feed and re-run live. Three fixtures (a real RBI hike, a fake fraud claim from Telegram, a poisoned document) show the desk updating, holding a claim out, and quarantining a document.

### Tech stack
Node.js, Express 5, vanilla JS frontend, Claude API (`@anthropic-ai/sdk`, Claude Haiku 5.5 by default, Opus 5.5 optional), Yahoo Finance (`yahoo-finance2`), Google News RSS, Gnani Vachana TTS, Render

## My contribution
I designed the overall pipeline (guard → analyst → citation verifier → Bull/Bear/Skeptic debate → judge → explainer and paper portfolio). I made the key design calls: screening documents before any agent sees them, requiring every argument to trace back to a verified passage, and framing every forecast as a scoreable "beat NIFTY 50 in 4 weeks" probability instead of a buy/sell call. I set the risk limits and stress scenarios, wrote the three Market Shock fixtures to test manipulation resistance, chose Haiku 5.5 as the default model to keep each analysis around $0.01, added Gnani voice read-outs in 10 Indian languages with number-checked translations, built the mobile-first UI and deployed it on Render.

## What I learned
Setting guardrails for ai agents is mandatory, so screening documents before any ai agent reads them, plus mechanically checking that every number in a claim appears in its source, did more against manipulation than any amount of prompt instructions. Structured outputs and per-agent effort settings kept runs cheap and reliable, and the rule-based fallback meant the app never showed a blank screen. What's pending: The forecasts are not back-tested yet, and exchange filings still come in through the feed by hand. Logging of each agent actions for audit review.  What's Next: I need to score historical forecasts for calibration and add an official exchange filings source. Native/Regional Language adoption for all 10 languages using Speak to Text for User Inputs and Text to Speech for complete research desk translation. 
