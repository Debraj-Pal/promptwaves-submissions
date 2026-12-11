# Boglean

## Participant

- **Name:** Sanjay B
- **GitHub:** @Lonewalker0912
- **Team:** Solo
- **Teammates:** None

## Project

- **Repository:** https://github.com/Lonewalker0912/boglean
- **Demo / video:** Live at https://boglean.vercel.app · Video: https://youtu.be/7B9Zhqz4X6M · Devfolio: https://devfolio.co/projects/boglean-e4eb

### Problem

Problem statement: **Signal in the Noise**. Around me I keep seeing people, especially older family members and neighbours, lose money in the stock market because they buy whatever a YouTube Short or an Instagram reel tells them to. There is no logic behind the trade, no check on who is saying it, and often it is a pump-and-dump or an outright scam. Meanwhile the other side of the trade is increasingly institutional: funds and brokerages have research desks, analysts and risk teams, while a retail investor has a 30-second video. Most AI "stock pickers" don't help either: they sound confident, cite nothing and can be steered by a planted rumour. I wanted to give ordinary investors a small version of that research desk: one that shows *why* a stock might move, with every claim sourced, honest probabilities instead of hype, explanations in plain English and Hindi (with voice), and a firewall that catches the kind of fake tips these people fall for.

### Approach

A multi-agent research desk over 16 NIFTY 50 companies in 10 sectors:

- **Data from three independent sources:** Yahoo Finance (prices, NIFTY 50, valuation, quarterly results), NSE corporate announcements (official filings) and Google News RSS (headlines from many publishers), captured in a dated snapshot where every document links back to its original. Using several sources matters: numbers can be cross-checked against filings, one bad or delayed feed can't decide a forecast, and a shock claim (like "fraud at company X") is only accepted when an official filing or a second independent reputable outlet confirms it. That corroboration rule is exactly what stops a single viral post from moving the desk.
- **Firewall (code, before any model):** prompt-injection and hidden-text detection, source credibility, rumour and shock language, coordinated-hype clustering, and independent corroboration for shock claims. Rejected items never reach a prompt.
- **Agents:** a Researcher turns data into scored, cited signals; Bull, Bear and Skeptic argue from the same verified signals; a Judge pools them in log-odds space and shrinks toward 50% when evidence is weak, giving P(stock beats NIFTY 50 over 4 weeks).
- **Citations checked in code:** a claim survives only if its quote appears verbatim in the cited passage and every number in it appears there too (568/568 verified).
- **Risk:** a long-only paper portfolio sized by edge ÷ volatility, capped at 10% per stock, 30% per sector, at least 10% cash, and scaled until four stress tests lose at most 15%.
- **Live shock lab:** judges can submit a headline; a real RBI hike re-scores every forecast, a fake fraud claim is quarantined, a poisoned document is blocked.
- **Two engines:** a deterministic rule engine (default, zero model calls) and an optional Gemini engine with schema-validated replies. Gemini writes a one-call English and Hindi "what changed" explanation, read aloud with ElevenLabs, with a rule-based fallback after 8 seconds.

### Tech stack

TypeScript, Next.js 16, React 19, Tailwind CSS, zod, Google Gemini (Flash-Lite), ElevenLabs TTS, yahoo-finance2, node:test with happy-dom and Testing Library, c8, GitHub Actions, Vercel.

## My contribution

Solo project, so I built all of it: the problem framing (calibrated, cited, manipulation-resistant research for first-time Indian investors), the data pipeline over Yahoo Finance, NSE filings and Google News for 16 companies, the code firewall that screens every document before any model sees it, the Researcher / Bull / Bear / Skeptic / Judge agents with log-odds calibration, the in-code citation checker, the risk-capped paper portfolio with stress tests, the live shock lab judges can use, and Hindi explanations with voice. I made the rule engine the default and kept the LLM optional so the desk never depends on an API quota. I also did the quality work: accessibility (zero axe violations), Lighthouse 100s, 85 tests at 98.6% line coverage enforced in CI, deployment on Vercel and the demo video.

**AI disclosure:** I used Claude Code (Anthropic, Claude Opus 5.5) as my AI coding assistant, with the `frontend-design` and `dataviz` plugins for the UI and charts, and the Devfolio plugin to prepare my Devfolio submission. At runtime the app uses Google Gemini and ElevenLabs.

## What I learned

Calibration and honesty beat confidence: the walk-forward backtest showed price signals alone have little 4-week edge, so the desk shrinks its forecasts toward 50% and says so. Checking citations in code instead of trusting the model removed a whole class of hallucinations. Keeping the model out of the critical path made the demo fast, free and robust. Next I would widen coverage beyond 16 companies and run the full LLM engine on a paid quota to compare it against the rule engine.
