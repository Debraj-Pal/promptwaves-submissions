# SignalDesk

> Find the signal. Ignore the noise. Every claim is checked.

## Participant

- **Name:** Gourika Budhiraja
- **GitHub:** @Gourika55
- **Team:** AtenRise (named after Aten, the Egyptian sun disc, because we wanted to bring some light to noisy markets)
- **Teammates:** @AnshulAlgoS, @avanya06

## Project

- **Repository:** <https://github.com/Gourika55/signaldesk-promptwaves>
- **Demo / video:** <https://youtu.be/VAhPUj8Igjw>
- **Live site:** <https://promptwaves-eta.vercel.app>
- **Full live analysis:** <https://signaldesk-promptwaves-ulzw.onrender.com>

### Problem

If you are a new investor in India, most of what you see is tips, WhatsApp forwards and hype. AI tools don't always help either, because they can make up numbers, they don't show their sources, and a planted rumour or a hidden instruction can steer them. The team wanted a research desk that shows where every claim comes from, gives honest probabilities instead of promises, and doesn't fall for noise.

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

- I worked on setting up the SignalDesk project in my own GitHub repository and managing the codebase for submission.
- I explored the project's core features, including AI-powered financial analysis, market monitoring, risk assessment and explainable insights.
- I reviewed the project structure, frontend components and backend modules to understand how different parts work together.
- I contributed to preparing the project for submission and organizing its documentation.
- I worked on understanding how the system presents financial risks and evidence in a user-friendly way.

## What I learned

- I learned how AI can be used to analyze financial information and identify potential risks.
- I understood the importance of explainable AI and evidence-backed results.
- I faced challenges with GitHub authentication, repository permissions and pushing code, which helped me understand Git workflows better.
- I learned how different modules, APIs and frontend components work together.
- Next, I would like to improve my coding skills, test the system more thoroughly and contribute more independently to development.
