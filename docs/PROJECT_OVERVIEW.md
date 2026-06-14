# Market Cerdas — Project Overview

**Market Cerdas** is an AI-assisted ASX market research prototype. It combines news-driven sentiment scoring, technical chart analysis, fundamentals grading, and a Gemini-powered chat so researchers can move from raw market noise to a sourced opinion in one workspace.

> **Disclaimer:** This project is for research and software demonstration only. It is not financial advice.

## What problem it solves

Australian equity research is scattered across announcements, macro news, price charts, and fundamentals spreadsheets. Market Cerdas pulls those signals into a single flow:

1. **Ingest** news and announcements into scored events.
2. **Surface** market-wide and stock-level News Impact on dashboards.
3. **Chart** price action with auto-detected support, resistance, and patterns.
4. **Grade** fundamentals across valuation, quality, growth, and risk.
5. **Ask** the AI chat for a multi-source summary with citations.

---

## System architecture

```mermaid
flowchart TB
  subgraph Client["Browser (React + Vite)"]
    Home["Home chat"]
    Sentiment["Sentiment dashboard"]
    Technical["Technical tab"]
    Fundamentals["Fundamentals dashboard"]
    Watchlist["Watchlist"]
  end

  subgraph API["Express API (Node.js)"]
    ChatAPI["/api/chat"]
    SnapshotAPI["/api/sentiment/snapshot"]
    StockAPI["/api/stocks/:symbol/*"]
    DashAPI["/api/fundamentals/dashboard"]
  end

  subgraph AI["Google Gemini"]
    ChatModel["Chat models"]
    EmbedModel["Embedding model (optional)"]
    WorkerExtract["Worker extraction models"]
  end

  subgraph Data["Data layer"]
    Blob["Vercel Blob (prod snapshot)"]
    LocalSnap["Local snapshot.json (dev)"]
    Yahoo["Yahoo Finance (quotes + history)"]
    Alpha["Alpha Vantage (fundamentals)"]
    Postgres["Postgres + Drizzle (optional import)"]
  end

  subgraph Worker["Python sentiment worker"]
    Fetch["Fetch RSS / ComNews / Marketaux"]
    Extract["Extract events + factors"]
    Score["Score, decay, cluster"]
    Out["Write snapshot.json"]
  end

  Home --> ChatAPI
  Sentiment --> SnapshotAPI
  Technical --> StockAPI
  Fundamentals --> DashAPI
  Watchlist --> StockAPI

  ChatAPI --> ChatModel
  ChatAPI --> EmbedModel
  ChatAPI --> LocalSnap
  ChatAPI --> Blob
  SnapshotAPI --> LocalSnap
  SnapshotAPI --> Blob
  StockAPI --> Yahoo
  StockAPI --> Alpha

  Fetch --> Extract --> Score --> Out
  Out --> LocalSnap
  Out --> Blob
  WorkerExtract --> Extract

  Cron["Vercel daily cron"] --> Worker
```

---

## Step-by-step: News Impact pipeline

This is how a sentiment snapshot is produced and consumed.

```mermaid
sequenceDiagram
  participant Cron as Vercel cron (daily)
  participant Py as Python worker
  participant RSS as Official RSS / Marketaux
  participant Gemini as Gemini extraction
  participant Blob as Vercel Blob
  participant API as Express API
  participant UI as Sentiment UI + Chat

  Cron->>Py: Trigger free-news run
  Py->>RSS: Fetch latest headlines
  RSS-->>Py: Raw articles
  Py->>Gemini: Extract events, factors, entities
  Gemini-->>Py: Structured events
  Py->>Py: Cluster, score, apply decay
  Py->>Blob: Upload snapshot.json
  UI->>API: GET /api/sentiment/snapshot
  API->>Blob: Read latest snapshot
  Blob-->>API: JSON payload
  API-->>UI: Market + stocks + events
  UI->>API: POST /api/chat (with page context)
  API->>API: Hybrid retrieval from snapshot chunks
  API->>Gemini: Grounded prompt + citations
  Gemini-->>UI: Sourced research answer
```

### Pipeline stages (detail)

| Step | What happens | Output |
|------|----------------|--------|
| 1. Fetch | Pull items from RSS feeds and optional Marketaux | Normalized article records |
| 2. Extract | Gemini labels events, factors, symbols, sentiment | Structured event candidates |
| 3. Cluster | Group related articles across runs (optional history) | Deduplicated event set |
| 4. Score | Apply News Impact scoring + time decay | Per-event and per-stock scores |
| 5. Publish | Write `snapshot.json` to disk or Blob | Versioned snapshot artifact |
| 6. Serve | API reads snapshot for dashboards and chat | JSON for UI + retrieval |

Worker modes: **fixture** (demo, no API key), **free** (RSS + optional Marketaux), **live** (licensed ASX ComNews), **golden** (regression cases).

---

## Step-by-step: AI chat research flow

```mermaid
flowchart TD
  Start(["User asks a question"]) --> Intent{Intent detection}
  Intent -->|Technical / chart| Tech["Load OHLC history"]
  Intent -->|Prediction / outlook| Multi["Load history + fundamentals"]
  Intent -->|General research| Retrieve["Hybrid snapshot retrieval"]

  Tech --> SR["Support / resistance + patterns"]
  SR --> Summary["Server technical summary or chart block"]

  Multi --> Retrieve
  Multi --> Fund["Fundamentals context block"]
  Multi --> Tech

  Retrieve --> Chunks["Rank knowledge chunks"]
  Chunks --> Prompt["Build system prompt + citations"]
  Fund --> Prompt
  Tech --> Prompt

  Prompt --> Gemini["Gemini chat reply"]
  Summary --> Reply(["Structured reply to UI"])
  Gemini --> Reply

  Reply --> Disclaimer["Research-only disclaimer shown"]
```

Key behaviors:

- **Snapshot-aware:** Chat knows which page you are on (home, stock, event, sector).
- **Hybrid retrieval:** Keyword ranking plus optional Gemini embeddings over snapshot chunks.
- **Technical shortcut:** Pure chart questions can be answered from server-computed levels without calling Gemini.
- **Prediction guardrails:** Outlook questions synthesize technical + news + fundamentals with explicit non-advice framing.

---

## Step-by-step: Technical analysis flow

```mermaid
flowchart LR
  A["User opens Technical tab"] --> B["Fetch daily OHLC from Yahoo"]
  B --> C["Render Lightweight Charts candlestick + volume"]
  C --> D["Auto-analysis: pivot detection"]
  D --> E["Support / resistance clusters"]
  E --> F["Classic pattern scan"]
  F --> G["Overlay levels + pattern labels"]
  G --> H{"User toggles analysis?"}
  H -->|Yes| I["Show nearest support + resistance + all patterns"]
  H -->|No| J["Clean chart only"]
  I --> K["Optional: Ask AI to explain visible analysis"]
  K --> L["Handoff prompt with levels + patterns"]
```

Drawing tools (trend lines, Fibonacci, positions, brush, text) work in fullscreen mode with TradingView Lightweight Charts attribution preserved.

---

## Step-by-step: Deployment on Vercel

```mermaid
flowchart TD
  Git["Deploy from private repo"] --> Vercel["Vercel build"]
  Vercel --> Build["npm run build"]
  Build --> Static["Static dist/ on CDN"]
  Build --> Server["Compile production API bundle"]
  Server --> Fn["Serverless /api/* function"]
  Static --> Users["Users browse SPA"]
  Fn --> APIs["Chat, sentiment, stock APIs"]
  Cron["Daily cron /api/cron/sentiment"] --> WorkerPy["Python worker"]
  WorkerPy --> BlobStore["Upload snapshot to Blob"]
  BlobStore --> APIs
```

Production routing:

- **Static assets** and SPA routes → CDN + `index.html` fallback.
- **API routes only** → Node serverless handler.

See [deployment-overview.md](./deployment-overview.md) for hosting details.

---

## Tech stack

| Layer | Technologies |
|-------|----------------|
| Frontend | React 19, Vite, Tailwind CSS 4, React Router, Lightweight Charts |
| Backend | Express, TypeScript, serverless-http |
| AI | Google Gemini (chat, embeddings, worker extraction) |
| Sentiment worker | Python 3, unittest |
| Storage | Local JSON artifacts, Vercel Blob, optional Postgres (Drizzle) |
| Deploy | Vercel (Node + Python cron) |
| Market data | Yahoo Finance (history/quotes), Alpha Vantage (fundamentals) |

---

## Application structure (private codebase)

The runnable application is not published in this repository. At a high level, the private codebase is organized as:

```text
src/                  React pages, components, chart + chat client logic
server/               Express app factory, APIs, Gemini, snapshot store
api/                  Vercel entrypoints + Python cron
sentiment-worker/     News Impact pipeline (Python)
tests/                TypeScript + Python tests
docs/                 Architecture notes and deployment guides
public/               Static assets
```

---

## Live demo

**[stock-website-sigma.vercel.app](https://stock-website-sigma.vercel.app)**

---

## Related docs

- [README](../README.md) — public landing page
- [deployment-overview.md](./deployment-overview.md) — production hosting
- [technical-analysis-roadmap.md](./technical-analysis-roadmap.md) — chart analysis direction
- [asx-announcement-source-options.md](./asx-announcement-source-options.md) — data source tradeoffs
