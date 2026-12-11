# Signal in the Noise

## Participant

- **Name:** Iniya Srilekha Balasubramaniam
- **GitHub:** @Iniya-008
- **Team:** TechEnthusiast
- **Teammates:** S K Rubini (@rubinisk)

## Project

- **Repository:** https://github.com/rubinisk/promptwaves
- **Demo / video:** https://promptwaves1.vercel.app

### Problem

First-time investors in India often pick stocks from WhatsApp tips, social media hype and headlines. AI research tools could help, but most of them invent numbers, give no sources, make vague calls and are easy to fool with planted rumours or hidden instructions. We set out to build a research desk that is right, sourced and hard to fool, and that explains itself to a beginner.

### Approach

A guard screens every input before any agent sees it. It scores source credibility, rejects rumours and unverified fraud claims, catches coordinated pump posts (including reworded ones), and detects hidden prompt injections in HTML comments, invisible characters, base64, Hindi and Tamil. One poisoned page discards the whole uploaded document.

Five analyst agents (Bull, Bear, Quant, Macro, Filing) build cited claims from live NSE prices and the NIFTY 50 (Yahoo Finance chart API), Indian news (Google News RSS and Yahoo Finance news search) and uploaded filings (PDF or TXT). When an API key is set, Gemini 2.5 Flash runs a Bull vs Bear debate with rebuttals, and every quote must appear word for word in its cited source. A Skeptic agent shrinks confidence based on evidence quality and a walk-forward back-test (Brier score), and a Judge agent commits to a probability of beating the NIFTY 50 over 4 weeks.

The result feeds a risk-managed paper portfolio with position, sector, correlation and drawdown limits, VaR/CVaR and five stress tests. A plain-language explanation is written in 8 languages (English, Tamil, Hindi, Telugu, Kannada, Malayalam, Bengali, Marathi), and ElevenLabs reads it aloud. Judges can add a news item or document to the feed and re-run the analysis live; a 10-scenario attack self-test is built in. Everything works without paid APIs: rule-based fallbacks take over if Gemini or ElevenLabs is unavailable. Education only, not investment advice; paper trading only.

### Tech stack

Python (standard library only) on Vercel serverless functions, vanilla JavaScript ES modules, HTML and CSS, Google Gemini 2.5 Flash (optional Claude Haiku), ElevenLabs eleven_multilingual_v2, Yahoo Finance, Google News RSS, PDF.js, GitHub Actions with Ruff, mypy and unittest (66 offline tests). Claude (Anthropic) was used as an AI coding assistant, as disclosed in the project README.

## My contribution

I worked on research, presentation and the submission. I studied the participant handbook and turned the problem statement, the eight requirements and the scoring weights into a checklist we used to check the project. I researched the market data options and helped confirm that the README lists the data sources we actually use (Yahoo Finance and Google News) and discloses our AI coding assistant, as the rules require.

I recorded the demo video and took the screenshots. That meant planning a walkthrough that fits in about two and a half minutes: the 10-scenario attack self-test, a live analysis, the three Market Shock cases (real RBI rate hike, fake fraud rumour, poisoned filing), the paper portfolio, and a Tamil explanation read aloud. I wrote the Devfolio project write-up, including the problem it solves and the challenges we ran into, and completed the final submission before the deadline.

## What I learned

A demo works best when it shows the hardest proof first: opening with the attack self-test made "hard to fool" clear in seconds. Writing for judges taught me to state only what the project really does and to keep its limits visible, such as "education only" and "paper trading only". Mapping every feature back to the handbook's scoring made it easy to see what was missing. Next time, I would start the video and screenshots earlier and test the demo with someone who has never invested before.
