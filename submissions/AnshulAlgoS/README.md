# SignalDesk

> Find the signal. Ignore the noise. Every claim is checked.

## Participant

- **Name:** Anshul Saxena
- **GitHub:** @AnshulAlgoS
- **Team:** AtenRise (named after Aten, the Egyptian sun disc, because we wanted to bring some light to noisy markets)
- **Teammates:** Avanya, Gourika Budhiraja

## Project

- **Repository:** <https://github.com/AnshulAlgoS/signaldesk-promptwaves>
- **Demo / video:** <https://youtu.be/VAhPUj8Igjw>
- **Live site:** <https://promptwaves-eta.vercel.app>
- **Full live analysis:** <https://signaldesk-promptwaves-ulzw.onrender.com>

### Problem

If you are a new investor in India, most of what you see is tips, WhatsApp forwards and hype. AI tools don't always help either, because they can make up numbers, they don't show their sources, and a planted rumour or a hidden instruction can steer them. I wanted a research desk that shows where every claim comes from, gives honest probabilities instead of promises, and doesn't fall for noise.

### Approach

The main idea is simple: normal code decides what to trust, and the AI only works with what passes.

1. **Real data.** NSE prices and company financials from Yahoo Finance, news from Google News (we keep the original publisher), official RBI and SEBI feeds, and the GDELT news index. Our recorded run uses 10 NSE stocks and 155 documents.
2. **Filter first.** Every document goes through a prompt-injection and manipulation check (hidden HTML, invisible characters, lookalike letters, base64, even Hinglish and Hindi), hype words, source trust scores, and coordinated posting (the same text pushed from many accounts). Suspicious items are put aside before any agent reads them. For serious claims like fraud, the desk first runs a verify-first search on trusted news sites to see if anyone else reports it.
3. **Debate with proof.** A bull, a bear and a risk agent argue about each stock. Every claim must include an exact quote from its source, and a simple check throws out any claim whose quote isn't really in the document. The judge only sees the claims that passed.
4. **Forecast.** The chance that a stock beats the Nifty 50 in about 20 trading days. It blends a walk-forward statistical prior (the stock's own history, tested the way it would really be used, so it never peeks at the future) with the judge's view in log-odds, and stays between 25% and 75%. Trusted news, like an RBI rate hike, moves the affected sectors and shows which document caused it.
5. **Risk limits in code.** A paper portfolio with at most 15% in one stock, 35% in one sector, at least 10% cash, and four stress tests. These limits are in the code, not in a prompt.
6. **Simple explanation.** In English or Hinglish, with a read-aloud button, and always ending with a risk note.
7. **Tamper-evident forecast ledger.** Every forecast is saved in a SHA-256 hash chain, so each entry depends on the one before it. The site re-checks the chain in your browser, and if anyone edits a number later, the chain breaks and you can see exactly where.

**What we got in the recorded run:** 116 claims checked and passed, 4 rejected (about 97% citation accuracy), 40 AI calls with no errors. A fake fraud rumour and a poisoned document were both stopped and the forecasts did not move at all. Our 40-case attack suite (injection and rumour cases) is handled 40 out of 40. The site has 0 accessibility errors in an axe check on desktop and on a 375 px phone. The project has 186 tests with 95% coverage, and they run on every push.

### Tech stack

Python, pandas, numpy, yfinance, SQLite, Streamlit, NVIDIA NIM (an open model through an OpenAI-style API), plain JavaScript and CSS with some 3D animation for the site, Vercel (site plus a small Python function), Render, pytest, Hypothesis, ruff and GitHub Actions. I built it with help from an AI coding assistant, which is also mentioned in the repo README.

## My contribution

- Led SignalDesk from the first idea to the final deployment and worked on every part of it.
- Designed the core rule that makes it trustworthy: code filters and verifies first, and the AI only reasons over what survives.
- Ran the real experiments behind our numbers: the live market data run, the model run and the before-and-after Market Shock test.
- Built and deployed the Vercel site with its live filter, forecast ledger, read-aloud and voice input, and gave the Render app a matching look.
- Wrote the 40-case attack suite, the 186 tests and the CI checks, and fixed the accessibility issues an axe scan found.
- Put together the demo video and our submissions.

**Decisions I made:**

- **Trust is decided by code, not by the AI.** Filters, quote checks and risk limits run before and after the model, so a rumour or a hidden instruction cannot change a forecast.
- **Every claim needs an exact quote.** I chose to throw away any claim whose quote is not really in the source, even if that means fewer claims.
- **Probabilities stay between 25% and 75%.** Blending a statistical prior with the judge, and refusing to sound sure, felt more honest than a confident number nobody can back up.
- **Verify first for serious claims.** A fraud or ban rumour is searched on trusted news sites before it is allowed to count, instead of being believed or ignored.
- **Two deployments on purpose.** The full live run takes about four minutes and a cold start on a free server, so I added a fast Vercel site that shows the recorded real run and checks any item you paste in seconds.
- **Browser speech instead of a paid voice API.** Read-aloud and voice input work on any phone, need no key and send no audio anywhere.
- **Hash-chain ledger.** I wanted anyone to be able to check, in their own browser, that a past forecast was never quietly edited.
- **Hinglish replies.** Many Indian investors get tips in Hinglish, so the desk answers in the same language.

## What I learned

- Strict rules around the AI (source trust scores, exact-quote checks, risk limits written in code) made the system far more reliable than any clever prompt.
- Attacking our own filters with a 40-case suite showed me that every pattern I thought was safe had a gap until a test proved otherwise.
- Back-testing our forecasts showed me how hard beating the market is, so the desk stays close to 50% unless verified evidence moves it. I now trust a calibrated probability more than a confident one.
- Speed, accessibility and plain language matter as much as the model: a Hinglish reply, a read-aloud button and a fast page on a phone made the product feel real.
- Next I want to add more independent signals to the statistical prior, make the full live run quicker on a small server, and widen the trusted sources behind the verify-first search.
