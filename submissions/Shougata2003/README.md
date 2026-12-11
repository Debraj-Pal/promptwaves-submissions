# PromptWaves Research Desk — Signal in the Noise

## Participant

**Name:** Shougata Sikder
**GitHub:** @Shougata2003
**Team:** Solo
**Teammates:** None

## Project

**Repository:** https://github.com/Shougata2003/promptwaves-research-desk
**Demo / video:** https://youtu.be/Dj_7scU5GV0

### Problem

First-time Indian retail investors are surrounded by unverified social-media rumours, sensational headlines, and adversarial prompt injections disguised as financial news. Acting on ungrounded hype exposes beginners to avoidable portfolio drawdowns and false certainty. PromptWaves Research Desk solves this by separating verifiable financial signals from market noise and translating quantitative forecasts into plain-language, risk-capped insights.

### Approach

The system operates inside a Time Machine Market up to historical cutoff $T$ across 50 anonymised NSE companies (`Company A01`–`Company A50`) using anonymised filings, prices, transcripts, and macro releases without external live market feeds. Incoming items pass through a multi-stage sanitizer (`src/sanitizer.py`) that applies `NFKC` Unicode normalization, homoglyph folding, zero-width stripping, and Base64 payload inspection to quarantine prompt injections and unverified social rumours. Verified passages are indexed in `O(1)` by `(doc_id, passage_id)` (`src/retriever.py`) so `BullAnalyst`, `BearAnalyst`, and `MacroRiskAnalyst` only cite grounded evidence, while a `JudgeAgent` outputs Brier-calibrated 4-week probabilities (`Brier Score: 0.1537`), a portfolio optimizer enforces `25%` single-stock, `40%` sector, and `12%` stressed drawdown caps (`Sharpe: 1.51`, `Stressed Drawdown: 11.98%`), and a live workstation deployed at https://promptwaves-research-desk-rsht.onrender.com lets judges test real-time market shocks in English and Hindi.

### Tech stack

Python 3, ThreadingHTTPServer, HTML5, CSS3, Vanilla JavaScript, Inline SVG, Web Speech API, Pytest, Render

## My contribution

As the solo builder, I architected and implemented the end-to-end Python pipeline, security sanitizer, `O(1)` evidence retriever, multi-agent debate and Brier calibration engine, risk-capped paper portfolio allocator, and hardened HTTP server with strict CSP and payload-size controls. I also designed and built the WCAG 2.1 AA dark-mode financial workstation UI featuring inline SVG charts, statistical capital-allocation visuals, bilingual English/Hindi retail summaries with Web Speech Read Aloud support, the Live Market Shock Judging Hub, an 11-test automated verification suite, and the live Render cloud deployment.

## What I learned

Combining `(doc_id, passage_id)` citation enforcement with Brier shrinkage calibration prevented overconfident probability spikes while keeping pre-cutoff calibration sharp at `0.1537`. Designing the multi-stage Unicode and Base64 sanitizer also showed how easily hidden prompt injections can bypass naive keyword filters unless normalization happens before screening. Next, I plan to expand the historical stress-testing regime library and add downloadable audit reports for each live shock simulation.
