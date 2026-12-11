# Research Desk

## Participant

- **Name:** Aditya Kulkarni
- **GitHub:** @Aditya2375
- **Team:** Solo
- **Teammates:** None

## Project

- **Repository:** https://github.com/Aditya2375/nifty-research-desk
- **Demo / video:** https://github.com/Aditya2375/nifty-research-desk/releases/tag/demo-recording

### Problem

Retail investors and students see a stock rating without the reasoning behind it, or how unsure it is. Research Desk covers 20 large Nifty 50 companies and shows the numbered facts behind every forecast, with a source link, a date and the numbers for each one. It is education only, and paper trades only.

### Approach

Prices, volumes and statistics come from Yahoo Finance through yfinance, and headlines from Google News RSS. Every item becomes a numbered fact, and four views argue from those facts: Momentum, Reversion, Risk and Value. A judge combines them into one forecast, the chance that the stock beats the Nifty 50 over the next 20 trading days, held between 40% and 60% because that is as much confidence as the data supports. A short list of macro events, each with a number and an official source, can move a forecast by at most 3 points and is shown on its own line. Every headline, and anything pasted into the shock test, goes through a rule-based filter that returns a verdict with its reasons. The paper portfolio runs under fixed caps: 10% in one stock, 25% in a sector, at least 10% cash, at most 10 names, and a 15% maximum drawdown. There is no language model at runtime and no API key.

### Tech stack

Python, static HTML, CSS and JavaScript, a rule engine in engine.js, yfinance, Google News RSS, GitHub Actions for the weekday data refresh, MIT licensed.

## My contribution

I worked solo. I set the shape of the desk: 20 large Nifty 50 names, no language model at runtime, and every number traceable to a fact ID with its source and date. I kept the forecasts between 40% and 60% instead of letting them look confident, and I chose to publish the real backtest score rather than tune the rules until the chart looked good. I limited the macro override to a short list capped at 3 points, made the manipulation filter show a verdict for every item instead of dropping headlines quietly, fixed the paper portfolio limits, and checked the site copy and the README before release.

## What I learned

Fitting a 20-day rule across 20 stocks produced nothing: the slope came out at zero. I could have tuned it until the backtest looked convincing, and keeping the forecast near 50% and printing the honest score taught me more. The other lesson came from a bug in the shock test, where a matcher that tried the first word of each company name sent Tata Steel headlines to TCS; a verdict on the wrong company is worse than none, so it now matches on the ticker or the full name, and a test covers that case. Next I would want filings and earnings-call transcripts in the fact set, which the free sources do not give.
