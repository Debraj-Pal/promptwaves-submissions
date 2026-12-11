# Crosscheck

## Participant
- **Name:** Sarvesh Bijawe
- **GitHub:** @Sarvesh5273
- **Team:** Solo
- **Teammates:** None

## Project
- **Repository:** [Crosscheck source code](https://github.com/Sarvesh5273/crosscheck-promptwaves)
- **Demo / video:** [1 minute 51 second walkthrough](https://crosscheck-promptwaves.vercel.app/demo)
- **Live app:** [Crosscheck Research Desk](https://crosscheck-promptwaves.vercel.app/)

### Problem

A first-time investor can see a financial headline quoting the right number from the wrong reporting period. For example, Infosys reported ₹97,454 crore in revenue for six months and ₹49,244 crore for the September 2026 quarter. I built Crosscheck so someone can paste a claim and see the exact filing row that supports or contradicts it.

### Approach

Quick Check compares each assertion with registered evidence by company, metric, period, unit and reporting basis. In Market Shock, visitors can submit a claim or an eligible official document, inspect the decision history and see which evidence changed the research view. A July-to-October replay illustrates how new disclosures change the outlook.

The Analyst Council runs a fundamental analyst, a quantitative analyst and a sceptic, followed by a rebuttal and a separate judge stage. Role-specific prompts use approved evidence, and the application validates the model outputs and their references. Public sources include Infosys filings and earnings-call transcripts on SEC EDGAR, ECB rupee reference rates and dated Indian policy records. The public desk does not use live Indian equity prices.

Crosscheck publishes forecasts for an Infosys operating outcome and an exchange-rate outcome, with settlement rules and historical benchmarks. The Risk Lab applies the same hypothetical shocks to two fictional portfolios so visitors can see the effect of position, sector and drawdown limits.

### Tech stack

Next.js App Router, React, TypeScript, Zod, Groq with GPT-OSS 20B and 120B, Upstash Redis and Vercel.

## My contribution

I led Crosscheck as a solo participant. I set the product direction around checking investor claims against primary evidence and chose to demonstrate whether a disclosure actually changes the research view. I prioritized Quick Check so judges could inspect a claim even when new desk sessions were rate-limited. I used OpenCode and Codex to assist with implementation, review and submission preparation.

## What I learned

A citation can point to the right document while the claim still uses the wrong column. In testing, session limits could stop a visitor before they reached the claim checker, so I separated basic verification from the saved research session. Both forecast studies scored worse than a constant fifty percent benchmark on the available history. I would improve first-click council reliability and broaden issuer coverage with more verified evidence.
