# Pramaan: an AI research desk that can't be fooled by fake news, and gives you proof- pramaan.

## Participant

- **Name:** Anshumaan Das
- **GitHub:** @Anshhh0306
- **Team:** NasheliCode (solo)
- **Teammates:** None

## Project

- **Repository:** [github.com/Anshhh0306/Pramaan](https://github.com/Anshhh0306/Pramaan)
- **Demo / video:** [Live app](https://pramaan-desk-india.azurewebsites.net) · [Demo video (Vimeo)](https://vimeo.com/1254045482) · [Devfolio page](https://devfolio.co/projects/pranaam-b361)

### Problem

Indian retail investors get much of their market "research" from finfluencers, forwarded messages and headlines whose sources they can't check. AI research tools make this worse. They read a fake "Reuters" headline, a doctored filing or a hidden prompt injection with the same trust as an RBI release, and then make up a confident number. An AI that can be fooled is worse than no AI. Pramaan (प्रमाण, "proof") is built so that it judges the claim before it judges the stock.

### Approach

- **Trust comes from where data was fetched, never from what a document says it is.** Four tiers: primary (NSE/BSE filings and RBI/SEBI releases that we fetch ourselves from allow-listed document URLs), market data (the official NSE MCP server for live quotes), established news (ET, Mint, Google News), and unverified (anything pasted or uploaded).
- **Before any model sees text,** a guard quarantines prompt injections in English, Hindi and Hinglish, hidden HTML and zero-width characters. A provenance gate holds market-moving claims (fraud, default, raids) with zero effect unless a primary filing or two independent outlets confirm them.
- **Agents:** an isolated Gemini reader reads one document at a time and returns facts with verbatim quotes. A Bull and a Bear analyst then argue in parallel, a Skeptic attacks their claims, and a Judge sees only verified claims from trusted tiers. Every model call uses structured output (Pydantic schemas).
- **Code checks the model.** Each claim must quote its source verbatim. Code compares numbers, direction and negation between the claim and the quote, and removes and shows any mismatch. In a live run this caught Gemini adding a "neither … nor" that its source never said.
- **Honest forecast:** the probability that a stock beats the Nifty 50 over 20 sessions starts from a 3-year base rate. Adjustments are capped, and an out-of-sample Brier score tells the user when the number is weak evidence. A paper portfolio keeps risk limits in code (10% per stock, 25% per sector, at least 20% cash, stress tests).
- **Market Shock console:** inject the real 4 Dec 2026 RBI rate hike (the DLF forecast moves 48% → 40%), a fake fraud rumour (held, 40% → 40%) or a poisoned broker note (quarantined), and see the before/after diff. Explanations are in plain English and Hindi, with read-aloud.
- **When the free Gemini quota runs out,** the same pipeline runs with rule-based roles and the page says so. Every check still runs.

### Tech stack

Python 3.12, FastAPI, Pydantic, Google Gemini (gemini-4-hydrogen via google-genai), NumPy, the official NSE MCP server, plain HTML/CSS/JavaScript, pytest, Playwright + axe-core, ruff, mypy, GitHub Actions, Docker, Azure App Service.

## My contribution

This is a solo project, so I owned every decision from the idea to the live deployment. I built it as the architect and lead with AI coding agents: Claude Code wrote most of the code, and I used GPT (via Codex) and Antigravity as cross-reviewers, then checked their claims against tests and the live app. Decisions I made:

- I chose the problem (finfluencer-driven retail investing) and the core rule that trust comes from fetch origin, not from what a document claims.
- I Did the research with Gpt and Gemini and cross verified each of them and created the plan and architect to air tight the past mistakes.
- I chose Gemini as the runtime model, and required per-minute and daily caps so a public demo on a free-tier key can't be abused.
- I moved the deployment from Google Cloud Run to Azure App Service (India South Central) when the Cloud Run deployment didn't work out.
- I ran a penetration test against the live Azure deployment. It found that RBI's site-search page could echo attacker text as "primary evidence", and I had that fixed with regression tests.
- I ran a code-quality and testing push: 109 Python tests plus 4 Playwright + axe browser tests, 94% coverage, and mypy and ruff in CI.
- I made the desk honest when the AI quota runs out. It detects Google's daily-quota error and shows when the quota resets.
- I made the demo video, deck, logo and screenshots.

## What I learned

LLMs fail quietly. Gemini once flipped a claim's meaning with a negation that looked perfectly fluent, so the important checks have to be plain code, not another prompt. Even "official" sources need care: a search page on a regulator's site can reflect attacker text. Free-tier quotas shape the design, because a demo must stay honest and useful when the model is unavailable. Next I'd add more stocks and a longer out-of-sample backtest, and test the guard against a larger set of multilingual injection attacks.
