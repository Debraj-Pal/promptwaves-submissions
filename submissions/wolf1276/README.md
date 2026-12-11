# Strata

## Participant

- **Name:** Ahir Sarkar
- **GitHub:** @wolf1276
- **Team:** Solo
- **Teammates:** None

## Project

- **Repository:** https://github.com/wolf1276/promptwaves-evidence-desk
- **Demo / video:** https://youtu.be/THLqr6-oskk
- **Live research desk:** https://strata-promptwaves.vercel.app/desk

### Problem

First-time investors see a lot of market headlines, but it is hard to tell which claims are backed by dated, verifiable sources. I wanted a research desk that shows the evidence behind a decision and makes it clear when that evidence is not strong enough to act on.

### Approach

Strata displays timestamped NSE market observations from Yahoo Finance via yfinance. In Judge Mode, a reviewer can add a headline, rerun the review, and inspect the exact source passage or the reason the claim was excluded. The live evidence review is separate from the frozen 20-session Infosys forecast. The tested model did not beat the neutral baseline on Brier score, so the demo retains the 50% forecast and stays in paper cash rather than forcing a trade.

### Tech stack

Python, pandas, scikit-learn, yfinance, HTML, CSS, JavaScript, and Vercel. I used Codex and Gemini to assist with development and evaluation. The deployed evidence review uses deterministic checks, not a live language model.

## My contribution

I chose the external market data approach and shaped the research dashboard around how judges would use it. I defined the Judge Mode workflow: add a headline, rerun the analysis, and inspect the evidence behind the result. I also set the requirements for displaying forecast and paper portfolio outputs, reviewed the release, and supplied the demo video.

## What I learned

More stock rows do not necessarily mean more independent forecast dates. A neutral forecast is better than claiming confidence the evaluation does not support. Next I would test on fresh forecast dates and expand the catalog of verified sources.
