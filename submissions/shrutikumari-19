# PRAMAAN

<!-- Copy this whole folder, rename it to your exact GitHub username, and fill in every section below. Delete these comments. -->

## Participant

- *Name:* Shruti Kumari
- *GitHub:* @shrutikumari-19
- *Team:* Cloud_9
- *Teammates:* @shrutikumari-19, @coderkrishna45, @dipti-2211, @irfan91991, @kayden-vs

## Project

- *Repository:* https://github.com/kayden-vs/PRAMAAN
- *Demo / video:* https://youtu.be/S8WEO_YDTwg?si=_sJX3RARdwNDkiF_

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
Deploying PRAMAAN taught me how application configuration, dependencies, and storage requirements affect a hosted deployment. Render provided a practical way to share the application, while making sure the hosted setup behaved consistently required more attention than running it locally. Next, I would make deployment verification more repeatable and improve checks for application health and recovery after restarts.

## What I learned

<!-- 2–4 sentences: what worked, what didn't, what you'd do next. -->
I worked on deploying PRAMAAN to Render and making it accessible through a public URL. My contribution focused on getting the application hosted so judges and other users could access it outside the local development environment. This supported the team’s demonstration and submission of an accessible online version of the project.
