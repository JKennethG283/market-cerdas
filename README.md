# Market Cerdas

[![Live demo](https://img.shields.io/badge/demo-Vercel-000?style=flat&logo=vercel)](https://stock-website-sigma.vercel.app)
[![Focus](https://img.shields.io/badge/focus-ASX%20research-2ea043?style=flat)](docs/PROJECT_OVERVIEW.md)

**Market Cerdas** is an AI-assisted ASX market research prototype. It combines News Impact sentiment scoring, technical chart analysis, fundamentals grading, and a Gemini-powered chat in one research workspace.

> **Disclaimer:** For research and software demonstration only. Not financial advice.

## Try it

**Live demo:** [stock-website-sigma.vercel.app](https://stock-website-sigma.vercel.app)

## What this repository is

This is the **public documentation** repository for Market Cerdas. It explains the product, architecture, and research workflows with diagrams — without publishing the full application source code.

The runnable application is maintained in a **private repository** and deployed to Vercel.

## Documentation

| Doc | Description |
|-----|-------------|
| [Project overview](docs/PROJECT_OVERVIEW.md) | Architecture, step-by-step pipelines, tech stack |
| [Technical analysis roadmap](docs/technical-analysis-roadmap.md) | Chart analysis scope and pattern boundaries |
| [ASX announcement sources](docs/asx-announcement-source-options.md) | Data source evaluation for live ingestion |
| [Deployment overview](docs/deployment-overview.md) | How the app is hosted on Vercel (high level) |

## At a glance

```mermaid
flowchart LR
  User["Research question"] --> UI["React workspace"]
  UI --> API["Express API"]
  API --> Chat["Gemini chat + retrieval"]
  API --> Stocks["Quotes, history, fundamentals"]
  API --> Sentiment["Sentiment snapshots"]

  News["RSS, announcements, optional Marketaux"] --> Worker["Python News Impact worker"]
  Worker --> Score["Extract, cluster, score"]
  Score --> Snapshot["Snapshot store"]
  Snapshot --> Sentiment

  Chat --> UI
  Stocks --> UI
  Sentiment --> UI
```

## Research flow

```mermaid
flowchart TD
  A["Pick a stock, sector, or theme"] --> B["Review News Impact sentiment"]
  B --> C["Inspect chart, support, resistance, patterns"]
  C --> D["Check fundamentals grades"]
  D --> E["Ask AI for a sourced summary"]
  E --> F["Track names in a watchlist"]
  F --> G["Revisit when new snapshots arrive"]
```

## Main capabilities

- **AI market chat** — snapshot-aware answers with citations, technical levels, and fundamentals context
- **News Impact dashboard** — scored market events by source, sector, symbol, and category
- **Technical workspace** — candlesticks, auto support/resistance, classic patterns, drawing tools
- **Fundamentals grading** — stock-level and dashboard views across valuation, quality, growth, and risk
- **Watchlists** — browser-local follow lists for ongoing research
- **Scheduled sentiment refresh** — daily worker run with cloud snapshot storage in production

## Sentiment pipeline (step by step)

```mermaid
flowchart LR
  S1["1. Fetch news"] --> S2["2. Extract events"]
  S2 --> S3["3. Cluster + score"]
  S3 --> S4["4. Publish snapshot"]
  S4 --> S5["5. Dashboard + chat"]
```

Full sequence diagrams and component detail: **[docs/PROJECT_OVERVIEW.md](docs/PROJECT_OVERVIEW.md)**

## Tech stack (summary)

| Layer | Technologies |
|-------|----------------|
| Frontend | React, Vite, Tailwind CSS, Lightweight Charts |
| Backend | Express, TypeScript |
| AI | Google Gemini |
| Sentiment worker | Python |
| Deploy | Vercel (Node APIs + Python cron + Blob storage) |
| Market data | Yahoo Finance, Alpha Vantage |

## Contact / portfolio

Built by [JKennethG283](https://github.com/JKennethG283). For collaboration or portfolio inquiries, open an issue on this repository.
