# FlashCash: research that is right, sourced and hard to fool

## Participant

- **Name:** Jyothi D
- **GitHub:** @jyothisrinivasaan
- **Team:** Lunaryth
- **Teammates:** @dineshkannan2311, @Gayuoff

## Project

- **Repository:** https://github.com/jyothisrinivasaan/FlashCash
- **Live app:** https://34-72-104-71.sslip.io
- **Demo / video:** https://youtu.be/mcchPOS_AOs

### Problem

Anyone new to investing is surrounded by noise: tips in WhatsApp groups, hype on social media, fake "breaking news", even documents with hidden instructions written to trick AI tools. The AI tools that promise to help often make it worse. They quote numbers no filing contains, cite nothing, and sound certain without giving odds anyone can check. We wanted a research desk that is **right, sourced and hard to fool**, exactly as the brief asked.

### Approach

Think of FlashCash as an honest research team that has to show its working. It reads the filings, the market data and the news for you, argues both sides, and gives you a clear picture in plain words, with proof behind every line.

**What FlashCash does for you**

- **"I'm curious about a company."** You get a full research report in one place: what the company actually does, explained simply; a health check across 10 areas compared with its peers (is it growing, is it safe, is the price fair, who is buying); a Bull, a Bear and a Skeptic arguing its case and a Judge's verdict; the odds that it beats the market over the next month, with a likely price range; the risks in plain words; and a research memo you can save as a PDF.
- **"Someone sent me a tip."** Paste the WhatsApp forward or headline. FlashCash asks where it came from, checks whether any official filing or established outlet reports it, quotes back the phrases that are classic warning signs, compares its numbers with the company's real results, and gives you a clear bottom line, such as "treat this as hearsay".
- **"The news just moved the market."** Share it, and once it is verified, FlashCash works out which companies are exposed, re-checks them, and shows each forecast before and after, with the reason it changed. You can also simply ask "what if interest rates rise?" to see which companies would feel it most.
- **"I'm ready to start investing."** Enter your salary, expenses and savings, and it plans an emergency fund first, then how much can safely go into stocks for your comfort with risk. Practise with a pretend-money portfolio that has safety limits built in, and replay it through real past crashes.
- **"I'm completely new to this."** An eleven-step guided journey takes you from "Why invest?" to building your first portfolio, with read-aloud and plain-language explanations of the key terms.

And in **Judge Mode**, anyone can add their own news item or document and watch the desk re-check it and update its answer live.

**Why you can trust it**

- **Every number has a receipt.** When FlashCash says HDFC Bank's revenue grew 27.4% a year from FY2023 to FY2026, that figure was calculated by code from the company's financial statements, and one click takes you to the source and its date. The AI never invents or adjusts a number; it only explains them.
- **Nothing is said without proof.** Every sentence the AI writes carries a numbered source, and a checker removes any claim whose quote or numbers are not really in that source. In one real HDFC Bank analysis, it verified 32 claims and removed 4, and it shows you the ones it removed.
- **Rumours can't sneak in.** Every document is screened before any agent reads it. A forwarded "SEBI raids HDFC Bank" story was quarantined because no official filing or two independent outlets reported it, and the forecast did not move. A document with hidden instructions was blocked outright.
- **The AI can't overrule the maths.** The forecast comes from a model trained and tested on ten years of real prices. The AI Judge may only nudge it within a fixed limit set in code, and must say why.
- **It is honest about uncertainty.** Odds are never shown as a sure thing, and each stock's rank among its peers is shown with how that group has actually performed.

**How it works**

Behind the screen, 12 agents work like a newsroom, orchestrated with LangGraph:

1. The **Desk Head** collects live data from NSE filings and disclosures, RBI releases, Yahoo Finance and four news feeds, and the **Fact-Checker** screens every document, with a DeBERTa model catching hidden instructions.
2. **Four analysts** (business, price, news and economy) study the company in parallel, using about 80 metrics computed by code. A **LightGBM** model, trained on ten years of prices and calibrated against peer stocks, gives the probability, and **FinBERT** reads the tone of the news.
3. The **Bull, Bear and Skeptic** debate for two rounds, then the **Judge** decides, allowed to nudge the model's probability only within a fixed limit set in code.
4. The **Citation Verifier** checks every quote and number against its source, and the **Explainer** writes the answer you see.

A knowledge graph of companies, owners, sectors and economic factors works out which stocks a piece of news affects, so the right ones are re-checked.

### Tech stack

| Layer | Tools |
|---|---|
| AI agents | LangGraph and LangChain; DeepSeek V4 Flash on the live app, with Claude as an alternative |
| Machine learning | LightGBM, scikit-learn, FinBERT and DeBERTa (Hugging Face Transformers) |
| Data and analysis | pandas, NumPy, PyPortfolioOpt for the portfolio, NetworkX for the knowledge graph |
| App | Python and FastAPI; React, TypeScript and Tailwind CSS |
| Deployment | Docker on Google Cloud with HTTPS, GitHub Actions |
| Built with | Claude Code as our AI coding assistant |

## My contribution

I was responsible for the numbers and the models behind every forecast. Claude Code helped us build at hackathon speed, which gave me time to make sure each figure could be trusted. I chose the models: LightGBM for the forecast, with a simple logistic model as the baseline it had to beat, FinBERT for the tone of financial news, and DeBERTa for spotting hidden instructions. I set up honest testing, always on periods after the training data and with a gap so no future information leaked in. When our first calibration gave every stock almost the same odds, we switched to ranking each stock against its peers. I also picked the live data sources and the roughly 80 metrics across 10 pillars, and checked the computed values against the original filings.

## What I learned

Honest testing shaped the whole design: it showed that a month's move in a large company is hard to call, so we kept the forecast modest and show each stock's rank among its peers beside it. Our first calibration method did not work, and switching to peer ranking fixed it. Next, I would add a simple view of what growth each share price already assumes, so a new investor can tell whether a stock is expensive.
