# Argos

## Participant

- **Name:** Naga Maneesh Mogalla
- **GitHub:** @nagamaneesh
- **Team:** Solo
- **Teammates:** None

## Project

- **Repository:** https://github.com/nagamaneesh/argos-signal-desk
- **Demo / video:** https://www.youtube.com/watch?v=emo4PLG8xB8 (live app: https://argos-signal-desk-901741905186.asia-south1.run.app)

### Problem

India's first-time investors get most of their "research" from WhatsApp forwards, Telegram tip channels and influencer reels, where one fake "CEO arrested, sell now" message can move a stock before anyone checks it. AI tools often make this worse: they read whatever text they are given, so a rumour or a hidden "ignore all previous instructions" flows straight into a confident answer. I wanted a research desk that treats every input as hostile until proven otherwise, gives one honest number, and can prove why.

### Approach

Argos is a multi-agent desk over live Indian market data: yfinance NSE prices for 12 large caps and the Nifty 50, Yahoo Finance fundamentals, Google News RSS, and official RBI, SEBI and NSE feeds.

1. **Security Gate:** every item is screened before any agent sees it: source trust from the link's real domain, spoof checks (a "regulator" posting from t.me is downgraded), a prompt-injection scanner (zero-width characters, base64, hidden instructions), hype and copy-paste campaign detection, and severe-claim verification against filings, credible outlets and the stock's actual price and volume reaction.
2. **Quarantined Reader** (Gemini flash-lite, JSON mode): turns passages into facts, each with a verbatim quote.
3. **Debate:** Bull, Bear and Sceptic argue independently, then rebut each other. A Fact-Checker drops any point with no valid citation, a number not found in the cited evidence, or evidence that argues the other side.
4. **Blinded Judge:** reads the arguments as "Argument A/B/C" in a shuffled order, with the number shown last, to counter position and anchoring bias.
5. **Confidence Engine:** the probability (stock beats the Nifty 50 in 4 weeks) comes from transparent maths, a base rate plus capped, cited contributions with a humility shrink, never from the language model.
6. **Risk Manager:** a paper portfolio with position, sector and drawdown limits, VaR and stress tests on real crises.

Also: a WhatsApp forward checker, "Ask Argos" with cited answers, a track record, explanations in four languages read aloud with Gnani Vachana's Indian voice, and a live Market Shock round where judges add their own news item and re-run. It runs on Google Cloud Run with failover between two Gemini models and a deterministic offline mode used in CI.

### Tech stack

Python 3.11, Streamlit, Google Gemini API, Gnani Vachana TTS, Google Cloud Run, Cloud Build, Artifact Registry, Secret Manager, yfinance, pandas, Plotly, pypdf, defusedxml, pytest, mypy, ruff, GitHub Actions.

## My contribution

I built Argos solo, using Claude Code as an AI pair-programmer (disclosed in the project README). I made the product and design decisions and reviewed and tested every change:

- **Threat model:** treating every input as hostile, quarantining the reader, and keeping the final probability out of the LLM's hands.
- **Agents that check each other:** after a self-audit against published multi-agent research (MT-Bench judge bias, the MAST failure taxonomy), I added the blinded and shuffled Judge, the stance-support check in the Fact-Checker, and honest per-agent traces.
- **Shock Lab:** a 32-case attack suite (injections, fake news, campaigns, spoofed regulators) that runs in CI on every commit.
- **Reliability on free-tier Gemini:** model failover on outages and spent quota, a shared 30-minute analysis cache, and a fallback that shows the last full AI analysis instead of a weaker one.
- **The investor-facing product:** the forward checker, four languages with Gnani voice, the dashboard redesign, and the demo video.

## What I learned

Trust is the product. An AI that admits "no edge" and shows its sources is more useful to a first-time investor than one that sounds sure: our own calibration backtest found no edge over a coin flip (Brier 0.254 vs 0.250), and we published that rather than hide it. The hardest lessons were operational. Free-tier model quotas and outages on launch day taught me to design for failure first. Next I would tighten the citation check from a numeric tolerance to exact quote matching with direction and negation checks, and run a longer calibration study that includes news signals.
