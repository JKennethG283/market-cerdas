# Deployment Overview

High-level description of how Market Cerdas is hosted. The application source and secrets are kept in a **private repository**; this doc explains the public architecture only.

## Components

| Component | Role |
|-----------|------|
| **Vercel CDN** | Serves the built React SPA (`dist/`) |
| **Node serverless function** | Handles `/api/*` (chat, sentiment, stock data, fundamentals) |
| **Python cron function** | Runs daily News Impact refresh (`sentiment:free`) |
| **Vercel Blob** | Stores the latest `snapshot.json` for production |
| **Google Gemini** | Chat, optional embeddings, worker extraction |

## Request routing

```mermaid
flowchart LR
  Browser["Browser"] --> CDN["Static assets / SPA"]
  Browser --> API["/api/* serverless"]
  API --> Blob["Vercel Blob"]
  API --> Gemini["Gemini API"]
  API --> Yahoo["Yahoo Finance"]
  Cron["Daily cron"] --> Worker["Python worker"]
  Worker --> Blob
```

- Page navigation and assets load from the CDN.
- API calls hit the Express serverless handler only.
- Sentiment snapshots are read from Blob in production (with a bundled demo fallback when Blob is empty).

## Scheduled sentiment refresh

A daily cron (00:00 UTC) triggers the Python worker in **free-news mode**:

1. Fetch official RSS items (and optional Marketaux headlines).
2. Extract structured events with Gemini.
3. Score, cluster, and apply time decay.
4. Upload the snapshot to Vercel Blob.

The web app then serves that snapshot through `/api/sentiment/snapshot` and uses it for chat retrieval.

## Environment (categories only)

Production requires configured secrets for:

- **Gemini API** — chat and worker extraction
- **Vercel Blob** — snapshot read/write token (auto-injected when Blob is linked)
- **Cron auth** — optional bearer secret for manual cron triggers
- **Optional enrichment** — Marketaux API key for broader free-news coverage

Exact variable names and setup steps live in the private application repository.

## Plan considerations

- **Hobby vs Pro:** Long-running Python cron + Gemini extraction may need Pro-tier function duration limits.
- **Ephemeral disk:** Worker history features may be disabled in cron to stay within serverless constraints.
- **Demo fallback:** Production can serve a labelled demo snapshot until the first successful cron upload.

## Live instance

[stock-website-sigma.vercel.app](https://stock-website-sigma.vercel.app)
