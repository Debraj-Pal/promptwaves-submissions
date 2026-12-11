# Parakh

Test a stock tip before you trust it.

## Participant

- **Name:** Vikram Choudhary
- **GitHub:** @vikram-choudhary03
- **Team:** Solo
- **Teammates:** None

## Project

- **Repository:** https://github.com/vikram-choudhary03/parakh-desk
- **Live app:** https://parakh-desk.vercel.app
- **Demo / video:** https://youtu.be/rDd-SvG4Rgo

### Problem

First-time investors in India get stock tips on WhatsApp and Telegram every day, full of rockets, targets and "buy before Monday". Many are half true. On 10 Dec 2026, RVNL really did file an MoU with BEL on NSE, but the "₹50,000 crore order" and "target ₹300 in 2 weeks" in the forwards were invented. A beginner cannot tell which part is real, or what the stock's numbers mean.

### Approach

Parakh (परख, "to test before you trust") is a desk of AI agents. One run has five stages, streamed live to the browser:

1. **Gather:** live data from NSE MCP (quotes and end-of-day prices), NSE corporate filings, Yahoo Finance (2 years of prices, fundamentals, sector) and Google News. NSE's full equity list makes it work for any of 2,600+ listed companies.
2. **Guard:**
   - A Sentinel strips hidden instructions (HTML comments, hidden text, zero-width characters) and flags pump language.
   - A Chief maps the tip to stocks.
   - A Verifier searches NSE filings and major news. A tip is accepted only with a high-trust source; otherwise it is held back and cannot change any forecast.
3. **Debate:** Bull, Bear and Skeptic agents argue each stock, and a Judge writes the thesis. Every claim must cite an evidence ID and quote the passage it uses.
4. **Decide:**
   - Code, not a model, checks every quote and number against its source and drops claims that fail.
   - The forecast starts from a base rate (how often the stock beat the NIFTY 50 in past 4-week windows over 2 years). The Judge can move it by at most 15 points, and it is kept between 20% and 80%.
   - A paper portfolio is built within safety limits, and stress tests show the losses in rupees.
5. **Explain:** a plain-language view in English and Hindi, with terms explained on hover, checked by a compliance filter (no buy/sell advice).

An automated "Market Shock" script (8 checks: fake fraud claim, poisoned document, canary leak, real RBI rate hike) runs against the live site after each deploy.

### Tech stack

Next.js 16, React 19, TypeScript, Tailwind CSS 4, Zod, Upstash Redis, Vercel, Groq (gpt-oss-120b, gpt-oss-20b, Qwen), Gemini (fallback), Bolna (voice), Vitest, Playwright. Everything runs on free tiers.

## My contribution

I built Parakh solo, using Claude Code as my AI coding assistant (disclosed in the project README). What I personally decided and did:

- **PRD.** I built the full PRD with the product requirements by brainstorming with Claude: the agents and their roles, the live data sources, the verification and citation rules, the paper-portfolio limits and the Market Shock behaviour. The build followed it feature by feature.
- **Design planning.** I planned the beginner-first design: the four questions every result answers, the 100-dot chance display, terms explained on hover, Hindi support, and the portfolio shown in rupees instead of percentages.
- **Product direction.** I tested the first version as a complete beginner holding a WhatsApp tip and found it unreadable. So I changed the product from a 5-stock research tool to a tip-first flow: "Is the tip true? What does the desk think? Why? What does it mean for me?"
- **Scope.** I rejected a fixed list of 10 stocks and required it to work for any NSE-listed company. I also set the edge cases to handle in what users paste: long forwards, brand names, messages about no single stock, and brand-new listings.
- **Trust rules.** I chose the rules: real live data only, unconfirmed tips never change a forecast, a cap on how far the Judge can move the number, and a code-side citation check.
- **Testing and quality.** I ran the Market Shock checks on the live deployment, acted on the Hack2Skill AI evaluator's feedback, and drove a code-quality pass that fixed 6 bugs and grew the suite to 141 tests.
- **Demo.** I chose a real, same-day event (the RVNL–BEL filing) for the demo instead of a made-up example.

## What I learned

Rules enforced in code earned more trust than instructions in prompts. The citation checker and the Judge's 15-point cap stopped problems that prompt wording alone did not. The hardest tips were half-true ones, so verifying each claim separately mattered more than judging the whole message. Next, I would score past forecasts against real outcomes and show that track record to users.
