# VeriDesk

> AI that questions everything. Even itself.

## Participant

- **Name:** Chhandak Guin
- **GitHub:** @Chhandakguin
- **Team:** Vagabond
- **Teammates:** @Pragatiadak

## Project

- **Repository:** https://github.com/Chhandakguin/promptwaves-2026
- **Demo / video:** https://youtu.be/TqKhQHmYbXw
- **Live application:** https://veridesk.onrender.com/

Guest access instructions are available in the project repository.

### Problem

Imagine a first-time investor waking up to a viral post claiming that a company is involved in financial fraud. News outlets repeat it, social media amplifies it, and an AI assistant confidently recommends a decision without verifying the original source.

This made us ask a fundamental question:

**If AI is supposed to help us make better decisions, who questions the AI itself?**

### Approach

That question led us to **VeriDesk**, an autonomous financial research institution rather than another financial chatbot.

Instead of asking one AI model to produce an answer, we built a research desk where three independent Gemini-powered analysts investigate evidence, challenge each other's findings and present their conclusions to a Chief Research Officer.

But intelligence alone wasn't enough. We gave independent software departments the authority to reject unsupported claims, calculate financial probabilities, enforce portfolio risk limits and preserve auditable research records.

**AI reasons. Evidence decides. Risk has the final veto.**

#### Putting our own system to the test

We returned to the original fraud scenario through our Market Shock Laboratory. We introduced an unverified allegation and, separately, a malicious prompt injection designed to manipulate the system's decisions.

The results:

| What we tested | What happened |
|---|---|
| Unverified fraud allegation | Excluded from research |
| Malicious prompt injection | Quarantined |
| Forecast probability change | 0.00 percentage points |
| Additional simulated stress loss | ₹0.00 |
| Automated engineering tests | 210 passed |

Our fictional market demonstration produced a 78.57% historical outperformance estimate across 260 aligned trading sessions. The probability came from deterministic historical calculations, not an AI-generated guess.

We also extended the system to actual historical Indian market data through NSE MCP, SEC EDGAR, GDELT and RBI sources. Our local ICICI Bank pilot processed 309 aligned sessions but abstained from prospective forecasting when the required trading calendar could not be verified.

#### When our own AI became unreliable

During deployment, Gemini repeatedly returned HTTP 503 errors. Rather than disguise incomplete research as successful execution, we kept the deterministic engines functional and introduced an explicitly labelled simulated-AI demonstration mode.

Live Gemini execution was verified separately during development. The public demo uses fictional data and simulated AI, while real-market research was tested locally with simulated AI and remains restricted publicly due to source-rights considerations.

With a custom editorial interface, evidence-first research workflow and zero-cost deployment, VeriDesk brings institutional research principles into an experience designed for beginners.

### Tech stack

- **Engineering:** Python, FastAPI, Pydantic, SQLite
- **Intelligence:** Google Gemini API, structured multi-agent prompting
- **Interface:** HTML5, CSS3, JavaScript, Instrument Serif, Inter
- **Market data:** NSE MCP, SEC EDGAR, GDELT, RBI
- **Testing & deployment:** pytest, Node.js, Render, GitHub
- **AI development tools:** ChatGPT, Codex, Antigravity, Gemini, Google Stitch

## My contribution

- **Architecture:** Led system design and established the separation between AI intelligence and deterministic authority.
- **Prompt engineering:** Designed the seven-call research committee, agent responsibilities and cross-examination workflow.
- **Development:** Coordinated AI-assisted backend and frontend implementation, integration and technical reviews.
- **Validation:** Led financial logic verification, security testing, adversarial experiments and regression testing.
- **UI/UX collaboration:** Supported Pragati's design direction and integrated the interface with functional research workflows.
- **Deployment:** Managed Render hosting, Gemini troubleshooting and the transparent simulated-AI fallback.
- **Release management:** Led technical documentation, repository maintenance, demonstration preparation and final submission.

## What I learned

- **Intelligence needs accountability:** Effective prompts must be backed by independent safeguards and measurable validation.
- **Abstention is a strength:** A system should acknowledge insufficient evidence instead of manufacturing certainty.
- **Engineering requires adaptability:** External API failures taught me the importance of transparent fallbacks and resilient architecture.
- **What comes next:** Licensed market data, independent forecast calibration and broader adversarial testing.
---
