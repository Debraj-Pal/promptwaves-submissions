# NyayaDesk: the Market Courtroom

## Participant

- **Name:** Mo Zaid
- **GitHub:** @zairithm
- **Team:** Solo
- **Teammates:** None

## Project

- **Repository:** https://github.com/zairithm/nyayadesk
- **Demo / video:** Live app https://nyayadesk.streamlit.app · Video https://youtu.be/lAhE1C4NZec

### Problem

Challenge: *Signal in the noise*. Retail investors in India get stock "news" from WhatsApp forwards, Telegram pump
groups and clickbait. Most AI stock tools summarise whatever text they are given, so one fake headline or a hidden
prompt injection can flip the forecast. I wanted a research desk that treats every piece of news as a suspect and
forecasts only from evidence that survives scrutiny.

### Approach

NyayaDesk runs every stock through a courtroom:

1. **Evidence Locker (guardrail).** Every headline is scored before any agent sees it: source trust (RBI/SEBI/NSE
   above newsrooms above unknown sites above social forwards), a prompt-injection scan (direct, hidden HTML
   comments, zero-width characters, base64 blobs), a pump-and-dump hype score, a rule that severe claims (fraud,
   arrest, default) need a filing or a second independent source, and a check against the real price move.
   Failing items are quarantined with written reasons and carry zero weight.
2. **Bull and Bear Counsel** argue from live NSE prices and news, rumours included on purpose.
3. **Forensic Skeptic** strikes any claim whose quote is not literally in an admitted source.
4. **Judge** combines only sustained claims with a log-odds model, shrinks toward 50% when evidence is thin, clamps
   to 25–75%, and returns P(up) over N days, an 80% range and a "what would change my mind" list.
5. **Risk desk** sizes a ₹10 lakh paper portfolio with quarter-Kelly under per-stock, sector, gross and drawdown
   limits.
6. **Explanations** in English and Hindi with a voice read-out. Gemini is optional and only narrates; its text is
   discarded if it states a different probability, so an injection has no number to hijack.

An **Attack Lab** fires the Market Shock tests (real RBI rate hike, fake fraud forward, direct and hidden prompt
injections, pump rumour, real order win): 6/6 defended. Data: live NSE end-of-day prices and headlines from Yahoo
Finance via yfinance, with a clearly labelled offline fallback.

### Tech stack

Python 3.12, Streamlit, yfinance, pandas, NumPy, Plotly, Google Gemini (optional, google-genai), pytest (53 tests,
~96% coverage, incl. Streamlit AppTest UI tests), ruff, mypy, GitHub Actions CI, Docker, Streamlit Community Cloud.

## My contribution

I worked solo. What I did:

- **Problem framing and design.** Chose the "courtroom" idea: counsels argue, a skeptic verifies quotes, a judge
  forecasts only from surviving evidence, and the LLM is a narrator, never the decision-maker.
- **Guardrail rules.** Decided the source-trust tiers, which signals quarantine an item, the severe-claim
  corroboration rule and the 25–75% probability clamp so the desk is never overconfident.
- **Market Shock tests.** Defined the six Attack Lab scenarios and the expected ruling for each, and checked that
  fakes move forecasts by exactly zero while a real RBI hike still moves the right sectors.
- **Prompting and iteration.** Directed the build through prompts, reviewed every change, and pushed for fixes
  when results looked wrong (overconfident probabilities, a false price-contradiction flag on a Maruti earnings
  headline, flaky parallel yfinance downloads).
- **Quality and delivery.** Drove the refactor after the first AI evaluation (code quality 86 → 88, security
  99 → 100, overall 96.34 → 96.85), deployed the app, recorded the demo and handled both submissions.

## What I learned

Keeping the LLM out of the decision path made the system both safer and testable: every number is reproducible, so
prompt injection simply has nothing to change. Calibration mattered more than cleverness; honest 60% calls beat
confident 90% ones. Next I would add exchange-filing feeds (NSE/BSE announcements) as the top evidence tier and
backtest the judge's calibration over a year of data.

<sub>AI coding assistant used during the build: Claude Code.</sub>
