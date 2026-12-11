# SignalDesk

![SignalDesk: a cited, hard-to-fool AI research desk for first-time investors](assets/cover.png)

## Participant

- **Name:** Roshni Debnath
- **GitHub:** @roshnidbth
- **Team:** Solo
- **Teammates:** None

## Project

- **Repository:** https://github.com/roshnidbth/signaldesk-promptwaves
- **Demo / video:** live app at https://signaldesk-promptwaves.streamlit.app, demo video (2:23) at https://www.youtube.com/watch?v=nRtWdrYmruk, Devfolio page at https://devfolio.co/projects/signaldesk-0c21

### Problem

First-time investors in India often pick stocks from tips, social-media hype and headlines. AI could help them, but most AI "research" can't be trusted with real decisions. It invents numbers, cites no sources, makes vague calls that can't be tested, and is easy to steer with planted rumours or hidden instructions. SignalDesk is a research desk for these investors that is right, sourced and hard to fool.

### Approach

SignalDesk is a multi-agent pipeline. Its core is deterministic Python, so every number, probability and citation can be audited, and a language model can't invent a figure.

1. **Manipulation Guard.** It screens every document, filings included, before any agent reads it. It quarantines hidden prompt injections, coordinated hype campaigns, pump posts, and fraud allegations that nothing confirms. To find hidden instructions, it checks both the raw text and a cleaned copy, and it flags hidden content such as HTML comments and invisible characters. Quarantined items have zero influence.
2. **Research and citations.** Fundamentals, Momentum, Sentiment and Macro analysts turn trusted documents and prices into claims. A claim is published only if its cited passage exists and contains both the quote and every number in the claim.
3. **Debate and forecast.** A Bull, a Bear and a Skeptic argue from the verified claims. A Judge then commits to a probability that each stock beats the index over the next 4 weeks. The probability is calibrated by walking forward through visible history only, and it always stays between 12% and 88%.
4. **Risk Manager.** It builds a paper portfolio sized to the investor's profile: cautious, balanced or adventurous. The portfolio stays within limits on positions, sectors, cash, volatility and drawdown, and it is run through five stress tests.
5. **Explainer.** It explains everything in plain English or Hindi, with read-aloud. An "Ask the desk" assistant answers only from the desk's own evidence. Google Gemini is optional and only rewords finished summaries. If its wording adds a number, the wording is thrown away.

**Data:** SignalDesk uses no live market data. No dataset was shared during the hackathon, so it runs on a seeded synthetic market with planted attacks. It can load the organisers' data as CSV, JSON, JSONL or text, in any layout.

**Results on the synthetic market:**

- All 744 claims passed citation verification.
- All 3 red-team attacks were blocked.
- The out-of-sample Brier score was 0.228. A coin flip scores 0.25.

### Tech stack

Python (the research core uses only the standard library), Streamlit, Google Gemini through `google-genai` (optional), pytest (87 tests), Ruff, GitHub Actions and Streamlit Community Cloud.

## My contribution

This was a solo entry, built with Claude Code, Anthropic's AI coding assistant, which wrote the code from my brief. The project README says so, because the PromptWaves handbook requires AI tools to be disclosed. My own part was to direct the work, test it, make the design and product decisions, and ship it:

- **Brief:** I gave the agent the handbook's *Signal in the noise* problem and a hard deadline of 11 PM on 9 December.
- **Evaluation strategy:** I made the first Hack2Skill submission myself, and it scored 96.83/100. Code Quality was the weakest criterion, at 88. So I had the long functions split and a complexity limit enforced in CI, while all 87 tests kept passing and the outputs stayed the same.
- **Testing and design:** I tested the app's features myself and chose parts of the design, deciding what a first-time investor should see and how the desk should explain itself.
- **Data decision:** no dataset was shared, so I decided to submit on the synthetic market and say so openly.
- **Rules and deadlines:** I read the handbook and followed the organisers' updates. I caught that the schedule and the portal gave different deadlines, checked that the best Hack2Skill score counts and when manual review started, and confirmed that no dataset would be shared before we finalised.
- **Shipping:** the live app runs on Streamlit Community Cloud from my account. With the agent, I prepared the Hack2Skill and Devfolio submissions and the demo video.
- **Final review:** before judging, I had the Devfolio page, demo video, repo and live app checked the way a judge would see them.

**If I had built it by hand alongside Claude Code,** these are the parts I would have taken on myself:

- Writing the Manipulation Guard's attack cases: the pump campaign, the fake fraud rumour and the filing with a hidden prompt injection.
- Designing the investor-facing screens (the forecasts table, the Hindi explanations and the jargon buster) and testing them with first-time investors.
- Checking the forecasts: the walk-forward calibration and the Brier scores on the sealed weeks.
- Writing the README and the risk disclosures.

## What I learned

Keeping every number in deterministic code and checking every citation made the desk easy to trust and to test, and the guard stopped all three planted attacks. On the sealed four weeks, though, the forecasts were only about as good as a coin flip (Brier score 0.253), so being honest about uncertainty mattered more than the model itself. I also learned that an AI coding assistant works best with a clear brief, firm requirements, and tests and CI to check its work. Next, I would run SignalDesk on real market data and test it over many periods instead of one.
