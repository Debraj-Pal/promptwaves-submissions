# Signal Desk

## Participant

- **Name:** Shrey Sati
- **GitHub:** @satanrayshe
- **Team:** Solo
- **Teammates:** None

## Project

- **Repository:** https://github.com/satanrayshe/signal-desk
- **Demo / video:** https://youtu.be/0MmSU-UC0vI (live app: https://satanrayshe.github.io/signal-desk/)

### Problem

A first-time retail investor in India sees price charts, headlines and a stream of social posts about a stock, and some of those posts are planted. Most tools either give a confident "buy" with no sources or bury the reader in jargon. Signal Desk states a probability instead of a tip, shows where every reason came from, and refuses to let hype or prompt injection move its forecasts.

### Approach

Five agents run in the browser over a snapshot of 24 large NSE stocks (Yahoo Finance prices and fundamentals, Google News RSS headlines).

1. The **Skeptic** screens every feed item before any other agent sees it. It quarantines prompt injections (including hidden HTML comments and zero-width characters), coordinated hype bursts, promotional posts from weak sources, and severe claims that lack an official source or two independent publishers.
2. **Bull**, **Bear** and **Macro** turn the accepted evidence and price features into claims. Each claim has a signed log-odds weight and a verbatim citation: document id, offsets and the quoted text.
3. The **Judge** sums the weights and converts them into the probability that the stock beats the NIFTY 50 over the next 20 trading days. It shrinks that toward 50% by a factor fitted on a walk-forward backtest and clamps it to 15-85%.
4. A paper portfolio is sized from the forecasts inside hard limits (10% per stock, 30% per sector, 90% invested, 8% drawdown stop) and stress-tested.

Adding a feed item, or pressing one of the market-shock buttons (rate hike, fake fraud claim, poisoned document), re-runs the whole pipeline in about 30 ms and lists what changed and why.

### Tech stack

Plain HTML, CSS and ES modules with no build step and no runtime dependencies. Python and yfinance for the data fetch, Google News RSS for headlines, `node --test` for the test suite, GitHub Actions for CI and data refresh, GitHub Pages for hosting. Optional Gemini (gemini-2.5-flash) summary with the user's own key.

## My contribution

I worked solo. I chose to frame the output as a probability of beating the NIFTY 50 rather than a buy or sell call, and designed the five-agent pipeline with the Skeptic running before everything else. I set the weighting scheme: log-odds claims, diminishing weight for repeated claims, time decay, and a shrink factor fitted on a walk-forward backtest so a short sample cannot make the desk overconfident.

I built:
- the citation check, which re-reads every source and confirms each quote sits at its offsets;
- the quarantine rules, including shingle-based hype-burst detection and the corroboration rule for severe claims;
- the paper portfolio with its limits and stress tests;
- the three one-click market-shock tests and the Hindi toggle;
- the test suite that checks all of this on every push.

## What I learned

Keeping the agents honest was harder than building them. On the launch snapshot the walk-forward Brier score was about 0.2505 against 0.25 for a coin toss. The signals had no real 4-week edge, so I showed that in the app and kept the portfolio mostly in cash instead of tuning it until it looked good. Putting the Skeptic first worked well: the fake shocks and poisoned documents never touch a forecast. Next I would add full-article text and a longer headline history so the text signals can be calibrated properly.
