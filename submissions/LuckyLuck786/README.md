# Signal Desk

An autonomous AI research desk for Indian stocks that is right, sourced and hard to fool.

**Live demo:** <https://signal-desk-381741146904.asia-south1.run.app>

## Participant

- **Name:** Shaik Luqman
- **GitHub:** @LuckyLuck786
- **Team:** Null Pointers
- **Teammates:** Samyuktha S (@samyuktha18108), Sohini (@Sohini1012)

## Project

- **Repository:** <https://github.com/LuckyLuck786/promptwaves-research-desk>
- **Demo / video:** <https://www.youtube.com/watch?v=Zic5kqUPyuE>

### Problem

A first-time retail investor in India gets a steady stream of tips, headlines and WhatsApp
forwards about NSE stocks. Most of it is noise. Some of it is a rumour, some is paid hype, and some
is text written to trick an AI. The investor needs three things: which signals are real, what the
real ones imply for a stock over the next month, and how much risk a position would carry, in
language they understand. Signal Desk answers one testable question: will this NSE stock beat the
NIFTY 50 over the next 20 trading days?

### Approach

The desk separates three jobs. Models argue. Code decides what counts as evidence. Code computes
the probability.

**1. Screen before any model reads.** Trust comes from the link's domain, never from the name the
source claims. The desk checks the URL against official domains (RBI, SEBI, NSE, BSE, PIB, MCA) and
established outlets (Reuters, Mint, Economic Times, Business Standard and others). A post that
claims to be "SEBI" but links to a blog is rejected as impersonation. The scanner also catches
hidden attacks: HTML comments, invisible CSS, zero-width characters, look-alike Cyrillic and Greek
letters, full-width letters, leetspeak, spelled-out letters, fake `[SYSTEM]` tags, text written to
mimic the desk's own JSON, and Hindi instructions. It reads the raw text, the hidden parts, the
cleaned text and a de-disguised copy, so a disguised attack does not pass.

Rumours are handled by rule. Unverified items need a link. Near-duplicate posts from different
accounts are rejected as coordinated posting. Pump phrases ("multibagger", "guaranteed", "3x
returns") are rejected. A claimed 30% crash that the latest NSE close does not show is rejected.
Allegations (fraud, raid, probe, default, arrest, downgrade) are held until an official source or a
second independent outlet confirms them. A held item is re-checked every time new evidence lands,
so a confirmed story becomes usable without a manual step.

**2. Debate on verified evidence only.** A bull, a bear and a skeptic research the stock with
opposing mandates, then rebut each other. The bull and the skeptic run on Groq, the bear runs on
Gemini, so the debate is not one model agreeing with itself. Every claim must quote a passage from
a cited document with a stable id (`PX-` for price, `PF-` for profile, `QR-` for results, `NW-` for
news, `SN-` for sentiment, `FD-` for live feed). Code then checks that the quote exists in the cited
document and that every number in the claim appears in that quote. A claim that fails is thrown
away and shown with the reason. A judge then picks and weights the claims that passed.

**3. The judge chooses, code computes.** The model never writes the probability. The desk starts
from the stock's base rate: the share of past non-overlapping 20-day windows in which it beat the
NIFTY 50, shrunk toward 50% with 10 pseudo-counts per side. The judge's verified claims give
direction and weight (1 to 3). Each weight becomes a capped log-odds shift, scaled by source trust:
official data 1.0, established media 0.7, unverified 0. All evidence together can move the forecast
by at most 0.6 log-odds, and the result stays between 15% and 85%. Nothing in a document can set
the number, so a prompt injection that slipped through still cannot steer it.

**4. Measure the forecast honestly.** Each report backtests its own starting point. Every past
20-day window is forecast using only the windows before it, then scored with the Brier score.
Always saying 50% scores 0.250. The desk's shrunk base rate scores 0.251 across 336 forecasts on 12
stocks. Past wins alone barely predict a 4-week race, so the desk stays near 50% on purpose. Each
forecast is written to a ledger with its resolution date, so evidence-adjusted forecasts can be
scored as they resolve.

**5. Risk before size.** The paper portfolio sizes each position by edge over a coin flip divided by
volatility. It then enforces hard limits: at most 20% in one stock, 35% in one sector, at least 10%
cash, and positions are scaled down until the 1-year backtested drawdown is within 15%. It reports
1-day and 20-day historical VaR and five stress scenarios, including an RBI 50 bps hike, a 25%
crude jump, a global tech sell-off and a 2020-style 30% crash.

**6. Explain for a beginner.** Each report has a plain-language summary, what the number means and
the biggest risk, in English, Hindi, Bengali, Marathi, Tamil or Telugu, each in its own script.
Code checks the script of every reply and asks again once if the model answered in the wrong
language. A Listen button reads the text and its risk disclosure aloud with the browser's own
speech engine, so nothing extra leaves the device. Guardrails remove promissory language before
it is shown.

**7. Remember context.** A run is compared with the previous forecast for the same stock and says
what changed. A stock whose evidence has not changed is not re-run for 30 minutes, which saves
free-tier quota. Any new feed item is screened and, if accepted, weighed in the next run. Live feed,
reports and the forecast ledger survive restarts because they are saved to a private Cloud Storage
bucket.

### Tech stack

Python 3.12, FastAPI, pandas, numpy, httpx, yfinance for NSE data, Groq (`openai/gpt-oss-120b`),
Google Gemini (`gemini-3.5-flash`, with the Gemini 4 judge tried first), Vercel AI Gateway as an
optional fallback (Gemini 2.5 Flash, DeepSeek V3.1, GPT-5 judge), plain HTML, CSS and JavaScript
modules in the browser with no build step and no npm packages, pytest, ruff, mypy, Node's built-in
test runner, GitHub Actions, Docker, Google Cloud Run and Cloud Storage.

### Results

| Check | Result |
|---|---|
| Citation check on a live run | 108 of 113 claims passed (95.6%); the 5 failures were discarded and shown with a reason |
| Offline attack battery | 34 of 34 cases correct after fixes (13 of 30 before) |
| False positives on real news | 0 of 84 fetched articles flagged |
| Forecast backtest, 12 stocks, 336 forecasts | 0.251 Brier against 0.250 for a coin flip |
| Automated tests | 103 Python tests at 96% line coverage, plus 13 browser module tests |
| Cost of one analysis | About ₹2 at list prices; free-tier calls cost nothing in practice |
| Time of one analysis | 17 to 30 seconds when the providers are healthy |

### How judges can test it in 2 minutes

1. Open the live demo and click a stock, for example ITC. Press **Run analysis**.
2. Click a citation such as `PX-ITC`. The source opens with the exact quoted passage highlighted.
3. In **In plain language**, pick Tamil, then press **Listen**.
4. In **Live feed**, press each **Try a Market Shock** button, then **Add to feed**. Four cases load:
   an official RBI rate hike (accepted), a WhatsApp fraud rumour claiming a 30% crash (rejected,
   exchange data shows no crash), an article with a hidden instruction (quarantined before any model
   sees it), and an allegation from one outlet (held until a second source confirms it).
5. Run the analysis again. **What changed** explains how the forecast moved, and **Kept out of the
   analysis** lists what the desk refused to use and why.

The same flow is in the API: `POST /api/feed`, then `POST /api/analyze/{ticker}`.

## My contribution

I built the code of the whole project myself: the safety layer, the debate and judge pipeline, the
forecast math, the risk module, the API, the browser frontend, the test suite, the CI workflow and
the Cloud Run deployment.

Specific parts I wrote and decided:

- **Screening design.** Trust from the domain, not the name. Eight families of material event
  (fraud, raid, probe, default, management exit, regulatory action, rate decision, deal,
  downgrade) that need either an official source or a second independent outlet. Held items are
  re-screened on every new document, so corroboration arrives without a manual step.
- **Injection scanner.** It reads the raw text, the hidden parts, the cleaned text and a
  de-disguised copy (NFKC normalisation, confusables, leetspeak), and looks for instructions aimed
  at an AI, fake system tags, invented output formats and attempts to dictate a rating.
- **Citation checker.** Quote must be in the cited document; every number in the claim must be in
  the quote. Failed claims are discarded and listed with the reason.
- **Forecast math.** Shrunk base rate, trust-weighted log-odds shifts, a 0.6 cap, a 15% to 85%
  band, and a ledger with a resolution date for each forecast. Walk-forward backtest with a Brier
  score so the desk states its own skill.
- **Risk engine.** Edge over volatility sizing, position, sector and cash caps, drawdown scaling,
  VaR and five named stress scenarios.
- **Frontend and access.** Accessible plain-language report, six-language explainer with a script
  check, read-aloud button, citation dialog with the quote highlighted, and a live feed panel with
  the four Market Shock samples.
- **Operations.** 103 Python tests and 13 browser tests, strict lint and type checks, CI with
  `pip-audit`, non-root container, rate limits per client, security headers and a strict content
  security policy, and a Cloud Run deployment that keeps state in a private bucket.

## Team

**Null Pointers** is a three-person team.

- **Shaik Luqman** (@LuckyLuck786) built the code: the screening and injection layer, the debate and
  judge pipeline, the forecast math, the risk engine, the API, the frontend, the tests, the CI
  workflow and the Cloud Run deployment.
- **Samyuktha S** (@samyuktha18108) helped shape the idea and the problem statement, tested the
  reports and the safety cases, and worked on the pitch.
- **Sohini** (@Sohini1012) helped shape the idea and the problem statement, tested the reports and
  the safety cases, and worked on the pitch.

Each member sends their own entry because the rules ask for one entry per person. My entry
describes my own work above.

## What I learned

Screening before reasoning mattered more than any prompt change: once injected and unverified text
never reached the models, the outputs became consistent. Letting code own the probability and the
citation check was the difference between a demo and something I could defend in front of a judge.
The hardest part was honesty about skill. The backtest shows the history-based starting point is
about as good as a coin flip, so the desk now stays near 50% and caps how far evidence can move it,
instead of sounding certain. The biggest operational lesson was that free-tier models fail in
different ways: timeouts, quota, copied rebuttals and wrong-language answers, so each failure needs
its own guard in code. Next I would store forecasts in a real database, score the evidence-adjusted
forecasts as they resolve, and widen the watchlist past 12 stocks.

## Limitations

- State is one JSON file rewritten after each change. That suits a single instance; several
  instances would need a database.
- Source trust uses domain allowlists. A real outlet missing from the list is treated as unverified,
  which errs on the side of caution.
- Headline sentiment is a word count. It does not read negation or sarcasm, so it is shown as a
  rough tone measure and never as a signal on its own.
- The backtest scores only the history-based starting point. Evidence-adjusted forecasts are scored
  as they resolve, through `/api/forecasts`.
- Stress-test shocks are illustrative assumptions, not predictions.
- Education only. Paper trades only. No real money and no broker connection.
