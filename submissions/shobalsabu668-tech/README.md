# SignalForge

## Participant

- **Name:** Shobal Sabu
- **GitHub:** @shobalsabu668-tech
- **Team:** AMLABERS
- **Teammates:** @nex1223

## Project

- **Repository:** https://github.com/nex1223/SIGNALFORGE-Promptwaves
- **Demo / video:** https://github.com/nex1223/SIGNALFORGE-Promptwaves/releases/tag/promptwaves-submission (2 min 14 s, with captions)
- **Live walkthrough:** https://shobalsabu668-tech.github.io/signalforge/ (rebuilt from the team repo every 15 minutes)

### Problem

Market research assistants built on language models can be swayed by a rumour, or by a news
passage that smuggles in instructions, and they rarely show where a claim came from. PromptWaves
challenged teams to build a desk that argues both sides, cites its evidence and only trades on
paper. Our answer, SignalForge, lets nothing but verified evidence change a forecast.

### Approach

Each source passage is read by Bull, Bear and Forensic roles, and a Judge gate decides what
counts as evidence. A claim survives only if it matches its source sentence exactly; unverified
rumours are held until corroborated and instruction-like text is quarantined. Surviving evidence
updates a versioned probability, which feeds a paper portfolio whose risk limits are enforced in
code. Judges can inject a market event and watch the forecast move with receipts on both sides.
In line with the rules, no external or live market data is used: the desk admits only the
official dataset, and the demo runs on synthetic fixtures because those files were not supplied.

### Tech stack

Python 3.12, FastAPI, Pydantic, SQLite, Pytest, Ruff, plain HTML/CSS/JavaScript, GitHub Actions.
AI coding assistant: Claude Code (disclosed in the project README).

## My contribution

I made the desk easier to judge and harder to break. On the review side, I built the overview's
signal-path figure, which traces one source passage through the three readings and the Judge
gate to the forecast, with an event replay, plus a reviewer guide and a test that keeps the
walkthrough consistent. On the security side, I hardened the HTTP boundary (host checks, a fix
to the failed-key lockout, security headers on every response, bounded offsets), added tests for
the boundary, the importer's rejections and the operator tools (from 32 to 92 passing tests,
with 96% branch coverage), set up linting and a secret scan in CI, and fixed the high-contrast
rendering. I also produced and published the 2-minute demo video with captions. I deployed the
live walkthrough on GitHub Pages and set it to rebuild from the team repo every 15 minutes.

## What I learned

Testing the paths nobody had tested found real gaps, including one in the failed-key lockout.
Showing the signal path visually made the evidence gate much easier to explain than any
paragraph. Next I would run the full pipeline on the official dataset and measure calibration.
