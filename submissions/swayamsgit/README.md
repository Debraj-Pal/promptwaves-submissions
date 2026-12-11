# Quorum

## Participant

- **Name:** Swayams Mohanty
- **GitHub:** @swayamsgit
- **Team:** Solo
- **Teammates:** None

## Project

- **Repository:** https://github.com/swayamsgit/quorum
- **Demo / video:** live at https://quorum-d06.pages.dev, 46 s demo at https://quorum-d06.pages.dev/media/quorum-demo-narrated.mp4

### Problem

Retail investors in India now get research-speed answers from AI, and a wrong answer looks exactly like a right one. A model will state a number, cite a filing that does not say that, and sound just as sure as the one time it was right. Nothing in that is checkable afterwards, and being wrong costs the model nothing. Quorum is an equity research desk for first-time investors where every claim has to survive a check against the document it came from before it reaches the page.

### Approach

The desk runs in this order.

1. Triage before anything reads the corpus: instruction-injection scan, provenance tiering, claim grounding (every figure has to appear in a primary document for that company), coordinated-burst detection. Items that fail are quarantined or marked unverified before an agent can cite them.
2. Parse reported results out of the filing text itself, not out of a tidy table.
3. Four agents argue each name independently: fundamentalist (filings), technician (price and volume), sentiment (verified news), skeptic (everything the others used).
4. A judge re-reads every cited passage against the document it claims to quote. If the quote is not there, the argument is struck and never reaches the thesis. On the shipped run 285 of 294 citations passed and 9 were struck.
5. A logistic model over nine evidence features gives the probability that a name beats the Nifty 50 over the next four weeks, with an 80% band, fitted walk-forward so it is only scored on sessions it never trained on.
6. The paper book is sized inside limits that are enforced while it is built: 6 names at most, 20% per position, 35% per sector, and the book halves when it is 8% below its high-water mark.
7. A plain-language read for a first-time investor, in English or Hindi, with every number traceable back to the passage it came from.

There is also a model layer behind the Ask the desk tab. A question goes to one Cloudflare Pages Function, which calls the model server-side so the key never reaches the browser. The model answers over a context pack built only from the desk's own numbers and documents, refused items included by id and never as citable text, and every sentence it states as fact has to carry a quote that the same judge finds character for character in the document it names. What fails is struck on the page.

Data is Yahoo Finance's public chart and fundamentals endpoints for 44 NSE companies and the Nifty 50, plus the RSS feeds of Economic Times, Business Standard, Mint, The Hindu BusinessLine, CNBC-TV18, Moneycontrol and RBI releases. No key, no account, no paid tier. The committed snapshot is 44 companies, 495 sessions from 2024-12-10 to 2026-12-10, and 518 documents (398 reported results statements, 114 news items, 6 RBI releases). Every number the desk prints is computed in the browser with no model. The only model call is the Ask the desk tab, server-side and on a free tier.

The numbers on that snapshot: 285 of 294 citations verified with 10 struck; Brier 0.2512 against 0.2510 for always guessing the base rate, over 15,180 out-of-sample predictions in six rolling folds; 68 of 68 planted attacks caught, 0 of 518 real documents wrongly accused, and 4 of 4 poisoned documents quarantined before analysis.

### Tech stack

Plain JavaScript. index.html, app.js, ai.js, the engine modules (core.js, triage.js, redteam.js, features.js, model.js, agents.js, judge.js, portfolio.js, narrate.js, narrate.hi.js, desk.js) and two stylesheets (styles.css, theme.css) are served as static files by Cloudflare Pages. One Pages Function, functions/api/ask.js, runs server-side and calls the Gemini API for the Ask the desk tab; its key is a Pages secret, not in the repository. The dataset is one committed file, dataset.json, a 1 MB snapshot of 44 NSE companies, 495 sessions and 518 documents pulled from Yahoo Finance's public endpoints and publisher RSS feeds on 10 December 2026.

## My contribution

Solo, no teammates. I set what the desk had to be and sent it back until it was that. The bar I gave on the first night was best in class, not a demo: every sentence in a thesis carrying the passage it came from, a judge that re-reads those passages and strikes the ones that do not hold, and nothing allowed near an agent until it had been triaged. The first interface came back looking like a generic dashboard, so it went back and came out as the paper and ink dossier it is now. Then I kept pushing on scope and on how solid it was, and by the end it had stopped being a stand-in: the version that shipped runs on real NSE prices, real reported results and real published news, because a desk that cites a filing has to be citing a real filing. I wrote it, with Claude and Codex helping me finesse the code. I ran each build on the live site and sent back what was wrong. The numbers in this entry are the ones the build prints, not ones I wrote down.

## What I learned

Starting on a stand-in dataset is the mistake I would not repeat: every number I liked on it had to be re-earned on real filings, and the ones that moved taught me more than the ones that held. The parts that worked were the unglamorous ones, a judge that re-reads a quote and a triage pass before any agent reads anything, because they turn a claim into something anyone can check. Next I want a social layer and a longer news window, which is the biggest hole in what the desk can see.
