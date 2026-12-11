# Signal in the Noise

## Participant

- **Name:** Aayushi Goel
- **GitHub:** @Aayu095
- **Team:** Solo
- **Teammates:** None

## Project

- **Repository:** https://github.com/Aayu095/signal-in-the-noise
- **Live demo:** https://signal-in-the-noise-ten.vercel.app
- **Demo / video:** https://www.youtube.com/watch?v=PpC3f0Yd0Bo
- **Devfolio:** https://devfolio.co/projects/signal-in-the-noise-193f

![The desk — masthead, shield counters and the live watchlist](assets/01-masthead-watchlist.png)

### Problem

Every day, first-time investors in India put real money on WhatsApp tips, hype and headlines, while institutions run full research desks. The problem statement asked for an autonomous AI research desk, and I decided the desk's real job was not to generate more opinions — it was to be impossible to fool. Signal in the Noise is a research desk that is right, sourced, and hard to fool: every claim it uses must earn its place, and everything else is visibly quarantined.

### Approach

The desk watches six large NSE companies with live market data (Yahoo Finance via yfinance) and a live news wire (Google News RSS). Every incoming document first passes a **manipulation firewall** that screens for prompt injection, hype language and unaccountable sources. Surviving claims are then verified by exactly two routes: **corroboration** (the same story carried by two or more independent outlets, matched by story clustering) or **ground truth** (a number that matches live market data). Everything else is stamped and quarantined — visible in the evidence ledger with its source passage, but locked out of the forecast and the portfolio.

Three agents debate each company using only verified evidence — a Bull, a Bear, and a Forensic agent whose job is hunting manipulation — and a Judge commits to a falsifiable forecast: a direction with a probability, the exact evidence that would change its mind, and a timestamped entry in a public Commitment Book. Surviving forecasts build a paper portfolio inside hard-coded risk limits (15% per stock, 30% per sector, 40% always in cash) with a one-click stress test and a printed enforcement log.

The **Testing Room** is where judges attack the desk live: a fabricated fraud headline, a poisoned document carrying a hidden instruction, a macro shock — or any rumour they paste in themselves. The rate-hike drill is a numerical model, not a narrative: the shock is priced through a tape channel (measured beta against the NIFTY 50) and a fundamental channel (sector equity durations, with a bank margin offset), and the forecast and portfolio are repriced by the relative impact. A Gemini layer (gemini-2.5-flash) polishes the Judge's written thesis using only the verified evidence pack — it may reword, but it can never change a number or add a fact. Every verdict is also explained in plain English and Hindi. Paper trading only; education, not investment advice.

![The evidence ledger — verified claims admitted, the rest stamped and quarantined](assets/03-evidence-ledger.png)

![The Testing Room — a fabricated fraud headline is quarantined and the forecast does not move](assets/04-testing-room.png)

### Tech stack

Python, FastAPI, yfinance (live NSE data), Google News RSS, Google Gemini API (thesis polish), vanilla JavaScript, Vercel. The reasoning core is deterministic and computed from live numbers, so the desk works even when the model layer is unavailable. Built with an AI coding assistant, as the event rules allow and the project README discloses.

## My contribution

I built this solo and owned every decision that shaped it. I chose the trust-first direction after reading the rubric: with one common problem statement, the win would be in citation accuracy and manipulation resistance, so the desk was designed to refuse to be fooled — and to prove it on screen. I set the verification rules (two routes only, quarantine by default), designed the Testing Room drills, and directed the interface: a financial-broadsheet look with stamped VERIFIED / QUARANTINED claims, because judges had to grasp the whole system in one glance. I tested the desk by attacking it myself, which caught real bugs before submission — including a false corroboration where two different stories verified each other just for sharing generic words like "lakh shares"; the matcher now requires distinctive shared tokens. I also caught that the Gemini model I had wired in was retired mid-event and moved the integration to the current model with a safe fallback.

## What I learned

Verification is much harder than generation. Making an AI say something plausible is easy; making a system that knows what it is allowed to believe — and can show its working claim by claim — is the real engineering. I learned to design for hostile inputs from the first line of code, to treat every model and data source as something that can disappear mid-event, and that the most convincing demo is one where the judge gets to attack the system themselves and watch it hold.
