# Signal in the Noise

## Participant
- **Name:** Jay Prakash Gupta
- **GitHub:** @gjayprakash
- **Team:** ek aur ek egyarah
- **Teammates:** @asjad-fleapo

## Project
- **Repository:** https://github.com/asjad-fleapo/signal-in-the-noise
- **Demo / video:** https://promptwars-web.onrender.com (live app; the first load can take about 40 seconds on the free plan). Demo video: https://github.com/asjad-fleapo/signal-in-the-noise/blob/main/docs/demo/signal-in-the-noise-demo.mp4

### Problem
First-time retail investors in India often act on tips, forwarded messages and social-media hype. Most AI research tools do not fix this: they state facts with no source, give confident calls with no probability behind them, and can be steered by a planted rumour or a document with hidden instructions. We wanted a research desk that a beginner can actually check. It is for education and paper trading only, not investment advice.

### Approach
Signal in the Noise is a multi-agent AI research desk covering 40 liquid NSE stocks. For each stock it answers one question: what is the chance of beating the NIFTY 50 over the next 4 weeks?

- **Live market data:** daily NSE prices and the NIFTY 50 benchmark (^NSEI) from yfinance, news RSS feeds, NSE/BSE corporate filings and RBI press releases. Every source is saved as a snapshot so a citation stays checkable.
- **Debate:** a Bull and a Bear argue from the same evidence, a Skeptic attacks both, a Verifier checks each claim against its source passage, and a Judge writes the thesis and gives a probability with a range.
- **Citations:** every claim links to a document and a passage. Claims without a source are dropped.
- **Guardrails:** a rule-based scanner runs before any model call, so rumours, hype posts and prompt injections hidden in documents are flagged and kept out of the analysis.
- **Market Shock:** when news is added, only the affected stocks are re-run, and nothing changes until the news is confirmed against a trusted source.
- **Honest scoring:** forecasts are written to an append-only ledger and scored with the Brier score once they resolve. Until then the track record is shown only as a labelled backtest.
- **Paper portfolio:** risk limits per stock and per sector, a drawdown stop and what-if stress tests.
- **Plain language:** explanations in English and Hindi, with read-aloud.

The final run on 10 Dec 2026 covered all 40 stocks with 355 model calls, at a cost of about ₹26, in under 9 minutes.

### Tech stack
Python 3.12, FastAPI, SQLite, yfinance, feedparser, React 19, Vite, TypeScript, Tailwind CSS 4, GPT-4.1 mini and nano through the Mesh API gateway, pytest, Vitest, GitHub Actions, Render.

## My contribution
I was the product thinker on the team. I did the product brainstorming and the research for this project: understanding the problem, studying how the real market works and how AI can be used for investment research, and thinking through what the product should do for a first-time investor. My teammate @asjad-fleapo has the technical knowledge and built the application. I did not write the code; my part was the product thinking, brainstorming and research behind it.

## What I learned
I learned how the real market works and how AI can be used in investment research. Working on the product side with a teammate who handled the build let me focus fully on the research and the product thinking. Our backtest did not beat a coin flip, so the honest next step is to score the live forecasts when they resolve on 6 Jan 2027.
