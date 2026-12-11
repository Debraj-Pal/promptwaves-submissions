# Signal in the Noise
 
## Participant
 
- **Name:** Abhin Krishna M P
- **GitHub:** @Abhin-Krishna-MP
- **Team:** NEMESIS
- **Teammates:** Alin Alex
 
## Project
 
- **Repository:** https://github.com/Abhin-Krishna-MP/signal-in-the-noise
- **Demo / video:** Not available
 
Tagline: right, sourced and hard to fool.
 
### Problem
 
First-time investors in India often decide from tips, social media hype and headlines. Most AI "research" tools are no better: they hallucinate numbers, give no sources, make vague confident calls, and can be steered by planted rumours or hidden instructions in documents. I wanted an AI research desk whose claims can be checked and whose behaviour holds up when someone tries to fool it.
 
### Approach
 
The system is a pipeline where code, not the model, makes the trust decisions.
 
- **Data:** live Nifty 50 prices through yfinance, with fallback per ticker to a SQLite cache and then a checked-in snapshot. Each stock and the index are aligned on their last common date, and every card shows a LIVE, DELAYED or SNAPSHOT badge with the "as of" date.
- **Evidence ledger:** every ingested document is stored with source, domain, trust tier, fetch time and content hash.
- **Manipulation resistance:** a hidden-text scanner strips invisible characters, HTML comments and instruction-like text. Source tiers come from a code-side domain allowlist, never from the LLM. Market-moving claims (fraud, probe, default) need official confirmation or multiple independent sources, otherwise they show as "Unverified, excluded". Near-duplicate posts collapse into one source (SimHash) and hype bursts are flagged.
- **Dual-LLM pattern:** untrusted text goes only to a tool-less extractor (Gemini, cheap model) that must return schema-validated JSON. The judge model sees only verified structured fields, never raw document text.
- **Citation verifier:** claims must carry a document id, quote and span. Code checks the quote appears verbatim in the stored document, and unverifiable claims are dropped and counted.
- **Forecast:** a quant baseline (relative momentum and volatility) gives the probability of beating the Nifty 50 over 20 trading sessions. The LLM may only nudge it within a strict cap, and only the quant model is backtested because LLMs may have memorised historical data.
- **Risk:** a deterministic optimiser enforces 10% per name, 30% per sector, a cash floor and a drawdown stop, shown as a PASS/FAIL table. Paper trading only.
- **Testing:** a 30-case red-team suite (10 real shocks, 10 fake fraud claims, 10 poisoned documents) runs in pytest and on a /scorecard page. The Inject box lets anyone paste text, a URL or a PDF and watch a stage-by-stage trace with before/after forecasts and portfolio.
 
Debate agents (Bull, Bear, Skeptic, Judge) and stress tests are not built; their pages are marked as planned rather than filled with fake content.
 
### Tech stack
 
Python 3.11, FastAPI, SQLite, vanilla JS and CSS, yfinance, Google Gemini API (gemini-3.5-flash-lite for extraction, gemini-3.5-flash for judging), pytest, axe-core for accessibility checks, Docker.
 
## My contribution
 
I worked on this with my teammate Alin Alex (team NEMESIS); he has his own submission describing his contribution. I used OpenAI Codex as the coding assistant in the terminal and Anthropic Claude for planning and review. Both are disclosed in the project README. My part was directing and verifying the work: I defined the architecture and the phase-by-phase prompts (data layer, citation verifier, manipulation resistance, UI, accessibility, security), and I decided the design rules, such as trust tiers set in code and the extractor having no tools. I tested every stage myself. I refreshed the price snapshots on my own machine, found that the Gemini key worked in curl but failed in the app, and ran the smoke test that exposed the schema bug. I spotted that four tickers were missing on the deployed site and that stale data was labelled LIVE, and I had that fixed. I also deployed the app and ran the live injection tests (poisoned text, fake fraud claim, clean item). I used the Hack2Skill evaluator feedback to drive the accessibility fix (45 to 99) and the later security hardening. I checked the git history for leaked keys and rotated the key that had sat in a template file.
 
## What I learned
 
Trust decisions belong in code, because a model told to "ignore instructions" is not a defence. Stale or partial data is a bigger practical risk than the model, and showing the "as of" date honestly matters more than hiding gaps. Mocked tests passed while the real model call failed, so live checks are essential. Next I would build the debate agents and stress tests properly, with real backends instead of placeholders.
 