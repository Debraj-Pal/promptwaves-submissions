# Signal in the Noise

## Participant

- **Name:** S K Rubini
- **GitHub:** @rubinisk
- **Team:** TechEnthusiast
- **Teammates:** Iniya Srilekha Balasubramaniam (@Iniya-008)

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

I led the build and made the product decisions. I mapped the handbook's eight requirements and the Market Shock round to features, then directed and reviewed the code across several iterations, using Claude as an AI coding assistant. These covered the manipulation guard (rumours, coordinated pump posts, hidden prompt injections), word-for-word citation checks, the risk-managed paper portfolio, ElevenLabs voice, the Indian-language explanations and the final UI redesign. I reviewed each version against the 10-scenario attack self-test and the test suite before accepting it.

I set up the GitHub repository and deployed the app on Vercel, and I fixed the deployment errors: a Python entrypoint error, API files lost when a web upload flattened the folders, and Vercel rebuilding an old commit. I configured the Gemini and ElevenLabs keys as server-side environment variables, so the browser never sees them, and checked the live site and APIs after each deploy.

## What I learned

Being hard to fool mattered more than being clever: screening inputs before any AI sees them, and checking every quote against its source, did more for trust than a bigger model would have. Building rule-based fallbacks first meant the app kept working when an API was slow or missing. Deploying taught me how serverless functions find their entry points and why folder structure matters. Working with an AI coding assistant taught me to judge every change by tests and the self-test, not by how convincing it looked. Next, I would add an official NSE data source, use full news article text instead of headlines, and test the explanations with real first-time investors.
