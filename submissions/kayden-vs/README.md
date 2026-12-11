# PRAMAAN

<!-- Copy this whole folder, rename it to your exact GitHub username, and fill in every section below. Delete these comments. -->

## Participant

- **Name:** Rohit Kumar Roy
- **GitHub:** @kayden-vs
- **Team:** Cloud_9
- **Teammates:** @shrutikumari-19, @coderkrishna45, @dipti-2211, @irfan91991

## Project

- **Repository:** https://github.com/kayden-vs/PRAMAAN
- **Demo / video:** https://youtu.be/S8WEO_YDTwg?si=_sJX3RARdwNDkiF_

### Problem

<!-- 2–4 sentences: what problem were you solving? -->
Company financial information is spread across filings and disclosures,
making it difficult for a beginner to understand a business and verify
the figures used in an analysis. AI-generated explanations can make this
harder when their supporting evidence and assumptions are unclear.
PRAMAAN helps users inspect company research, trace figures to their
sources, and explore how different assumptions affect an outlook.

### Approach

<!-- How does it work? Architecture, models, prompts, data sources (e.g. which live market data APIs you used). -->
PRAMAAN collects financial evidence for 14 Indian listed companies and
preserves source references alongside reported figures. It produces
reproducible filing-based outlooks and, with a model configured, uses
three analysts and a separate synthesis judge to examine the evidence.

Users can reopen saved research, inspect citations, and challenge a
report using supported evidence inputs or an explicit hypothetical
scenario. The application preserves the baseline and shows the resulting
comparison. A filing watchlist tracks estimates against later reported
results. Paper-trading examples run in an isolated synthetic simulation;
live market execution requires authorized market inputs.

### Tech stack

<!-- e.g. Python, FastAPI, LangGraph, Claude API, React -->
- Backend and research workflow: Python.
- Frontend: HTML, CSS, and JavaScript.
- Storage: SQLite locally, with PostgreSQL support.
- AI provider: Groq, using openai/gpt-oss-120b as the default model.
- Testing: Python tests, axe-core, jsdom, and browser checks.
- Deployment: Docker and Render.

## My contribution

<!-- What did YOU personally build or decide? Be specific: modules, prompts, integrations, evaluation. Required even if you worked solo. -->
I led PRAMAAN’s implementation and integration, building its Python backend and HTML/CSS/JavaScript research interface. I implemented filing ingestion and traceable citations, integrated the analyst-and-judge workflow and model-provider support, and expanded research coverage to 14 Indian listed companies. I also built the filing-based outlook and watchlist, saved-run and challenge-comparison workflows, financial visualizations, and the initial paper-portfolio simulation and risk checks. I added database persistence, deployment configuration, automated tests, and technical documentation, and integrated the team’s changes into the final project.

## What I learned

<!-- 2–4 sentences: what worked, what didn't, what you'd do next. -->
I learned how to combine source data, numerical calculations, and AI-generated analysis into a research workflow that users can inspect. Keeping calculations separate from model-generated explanations helped make the results easier to verify, while data availability limited parts of our original plan. Next, I would strengthen the data integrations and evaluate the system more thoroughly on unfamiliar inputs, incomplete evidence, and provider failures.
