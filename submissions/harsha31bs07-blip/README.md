# FinZeta

**A research desk for first-time investors in the NIFTY 50: verified claims open their evidence, a fake shock is held instead of acted on, and every forecast says how sure it is and why.** Company summaries in English, Hindi, Tamil and Kannada, with voice.

## Participant

- **Name:** Harsha BS
- **GitHub:** @harsha31bs07-blip
- **Team:** Solo
- **Teammates:** None

## Project

- **Repository:** https://github.com/harsha31bs07-blip/FinZeta
- **Live app:** https://finzeta.onrender.com (free tier: the first load after idle can take a minute)
- **Demo / video:** https://youtu.be/e3Y2x9ZGAGs (2 min)
- **Devfolio:** https://devfolio.co/projects/finzeta-980c

**Try it in one minute.** On the live app, open the **Market Shock desk**, pick a preset and press **Add and re-run**:

| Preset | What the desk does (on the shipped Dec 9 data) |
|---|---|
| Fraud claim | Holds it as *unverified*: a severe allegation needs an official filing first |
| Poisoned document | The injection scanner quarantines it before any agent reads it |
| Rate hike | Shows a labelled *scenario, not applied*, estimated from seven past RBI hikes (JSWSTEEL 51.6% → 44.1%) |
| Real RBI hike (Dec 4) | Matches it to the RBI release and reports it as already reflected in the data |

Then open any company and click a claim ID: a document claim opens the filing or news passage with the verified quote highlighted, and a price claim shows its metric, value, formula and window.

| At a glance | |
|---|---|
| Claims checked by code before they are shown | 307 of 369 passed; the 62 that failed were dropped, and the count is shown |
| How far the AI may move a forecast | At most two small steps, and only on verified decisive claims |
| Company summaries | English (written by Gemini from verified claims), Hindi, Tamil and Kannada; Listen (Gnani Timbre) and Speak it (Gnani Prisma) |
| Reproducible | `DESK_LLM=replay` re-creates the forecasts, citation verdicts and portfolio from 450 cached answers, with no API key |
| Tests | 310 (pytest), including keyboard and accessibility markup checks |

![Citation dialog: the verified quote highlighted in the NSE press release](assets/source.png)

### Problem

A first-time investor hears about a stock from a forwarded tip, a "filing" screenshot or a chatbot that answers confidently with no source. Tracing that back to the original record is hard, telling a real filing from a fake one is harder, and almost nothing says "I don't know". FinZeta is built the other way round: it shows its evidence, holds what it cannot verify, and puts a tested, bounded number on how sure it is.

### Approach

One rule behind every design choice: **language models read, argue and explain; code computes, verifies and sets the limits.**

1. **Screen** (code): an injection scanner, source trust tiers, corroboration rules and hype detection run before any model sees a document. For news corroboration, copies of one story count as one origin; the same post repeated across accounts triggers the coordinated-hype check. Documents reach the models as escaped data blocks, and the final probability is set by code, so "set the probability to 99%" has nowhere to go.
2. **Numbers** (code): price features and a walk-forward logistic model trained only on outcomes already known, shrunk toward the historical outperformance rate (an earlier-data fit kept a tenth of the raw model's deviation).
3. **Research** (LLM): extracts claims, each citing a passage with an exact quote, or a computed price metric.
4. **Verify** (code): a quote must be in its passage and its figures must match the cited evidence. Rupee amounts in lakh and crore are compared in rupees, so ₹10 lakh never matches ₹10 crore.
5. **Debate** (LLM): a fundamentals analyst, a forensic skeptic and a macro strategist argue each company and challenge each other.
6. **Judge** (LLM): proposes a direction and strength; code allows at most two small steps, and only on verified decisive claims.
7. **Portfolio** (code): a long-only paper portfolio with name, sector and cash limits, a drawdown brake and stress tests. No real money, no advice.
8. **Explain** (LLM + code): a plain-English explanation whose claim references and figures are checked; Hindi, Tamil and Kannada summaries are filled from the forecast values.

Models: research, debate and explanations request Gemini 3.5 Flash-Lite and the judge requests Gemini 3.5 Flash; in the submitted run, fallbacks (Gemini 3.1 Flash-Lite, 3.6 Flash) answered most research and judge calls. The README discloses this.

**Market data:** NSE filings and results PDFs, RBI policy releases, news feeds and 5 years of NIFTY 50 prices (yfinance). An item typed into the feed is first checked against the stored NSE and RBI records. If nothing matches and live checks are on, the desk tries the company's live NSE announcements or RBI's release feed (the cutoff is the India-time receipt date, never earlier than the snapshot) and shows what it checked.

![Company page: plain-language view, Listen, and the Hindi / Tamil / Kannada switch](assets/company.png)

### Tech stack

Python 3.12, FastAPI, pydantic, pandas, NumPy, scikit-learn, Google Gemini (google-genai SDK), Gnani Timbre v3.0 (text to speech) and Prisma v3.0 (speech to text) called from the server, vanilla JavaScript + HTML/CSS (no framework), pytest, ruff, Docker, Render.

## My contribution

I built FinZeta solo and directed its development end to end. As the project README discloses, Claude Code wrote most of the implementation and OpenAI Codex reviewed the design and code and contributed fixes. What I did myself was decide what to build, write the specs, set the acceptance bar and test every result against the test suite and the live app. The calls I made:

- **Code holds the guardrails, not prompts.** Models read, argue and explain; code computes the metrics, probabilities and portfolio weights and bounds every model suggestion.
- **Drop, don't soften.** A claim that fails its quote or figure check is removed, not reworded, and the number of dropped claims is shown.
- **Indian numbers and Indian time.** Lakh and crore are compared in rupees, and a live shock is checked as of its India-time receipt date, not the UTC one.
- **Hard to fool, live.** Scanner-flagged documents are quarantined before any agent reads them, a severe allegation waits for an official filing, and an unmatched shock is checked against the live NSE or RBI feed.
- **A "what if" that does not lie.** An unverified rate hike becomes a labelled scenario from past RBI decisions, shrunk toward no change and capped at 10 points per company, never a change to the official book.
- **Built for the person, and for the judge.** Plain language, summaries in four languages with Gnani voice, presets for a one-minute live test, reproducible replay, the deployment and the demo video.

![A fake fraud claim held as unverified](assets/fraud-held.png)

## What I learned

Indian finance breaks naive checks: the same digits mean very different money in lakh and in crore, and a late-evening UTC timestamp is already the next day in Mumbai, so verification had to be built around Indian units and India time. Four-week moves against the index are close to unpredictable from prices alone (on 3,029 held-out forecasts the model averaged 52.6% and 49.4% happened), so I shrank it hard and made verified evidence the only thing that moves a forecast further. Risk limits have a price: over the test period capped equal weight returned 7.0% against FinZeta's 2.6%, mostly because the drawdown brake held exposure at half for 157 of 307 days, and the app shows that next to the numbers. Next I would remove the survivorship bias (the history uses today's NIFTY 50 list), extend the live checks to BSE filings and SEBI orders, and add more Indian languages.
