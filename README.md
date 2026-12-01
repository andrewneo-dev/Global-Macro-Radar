# Global Macro Radar

A macroeconomic intelligence dashboard. It pulls financial news and economic data on a schedule, groups articles into macro themes, scores how fast each theme is heating up or cooling down, and lets you question the data through an AI analyst.

![Global Macro Radar dashboard](docs/dashboard.png)

*The dashboard in demo mode, which shows sample data when the backend is not running.*

## Why I built it

Macro signals are scattered across news sites, data releases and central bank statements. Following them by hand means the important shift is often noticed late. This project collects the inputs in one place and ranks what is moving.

## What it does

- **Automated ingestion.** A background job runs every 30 minutes, fetching news from NewsAPI across eight macro queries and six economic series from FRED (CPI, Fed funds rate, Brent crude, GDP, unemployment and the 10Y-2Y Treasury spread).
- **Theme tracking.** Each article is mapped to one or more of eight themes, such as sticky inflation, oil supply shock and central bank divergence, and tagged with regions, asset classes and a sentiment score.
- **Theme scoring.** Every theme gets a 0 to 100 score from its mention count and velocity (articles per day) over the past week, plus a hot, stable or cooling status.
- **Alerts and daily brief.** The pipeline raises alerts when themes cross thresholds and writes a short brief of the day's main signals.
- **Analyst AI.** Ask a macro question and the backend retrieves the relevant themes, insights and articles from the database, then sends them to OpenAI for a grounded answer. Without an OpenAI key it answers from the database alone.
- **Chain reaction simulator.** Describe an event, for example a hot inflation print, and get its likely downstream effects across policy, rates and asset classes. It uses OpenAI when available and a rule-based fallback otherwise.
- **Regional heatmap, narratives, calendar and search** views over the same data.

## Tech stack

| Layer | Tools |
|---|---|
| Backend | Python 3.11, FastAPI, SQLAlchemy, APScheduler, httpx |
| Database | SQLite by default; any SQLAlchemy-compatible database through `DATABASE_URL` |
| AI | OpenAI `gpt-4o-mini` (optional) |
| Frontend | React 19, Vite |
| Deployment | Docker multi-stage build, Railway config included |

## How it works

```
NewsAPI ─┐
         ├─► ingestion pipeline ─► keyword theme mapping, ─► SQLite ─► FastAPI ─► React dashboard
FRED ────┘   (every 30 minutes)    sentiment, regions                    │
                                                                         └─► OpenAI (chat, chain reaction)
```

Theme mapping and sentiment are keyword-based (`app/services/nlp.py`), which keeps the pipeline fast and free to run. The chat feature retrieves context with database queries rather than a vector store.

## Run it locally

You need Python 3.11+ and Node 20+.

```bash
# 1. Configure
cp .env.example .env        # add your NewsAPI and FRED keys; OpenAI is optional

# 2. Backend
pip install -r requirements.txt
mkdir -p data
uvicorn app.main:app --reload            # http://localhost:8000, API docs at /docs

# 3. Frontend (in a second terminal)
cd frontend
npm install
npm run dev                              # http://localhost:5173
```

Trigger the first data load without waiting for the scheduler:

```bash
curl -X POST http://localhost:8000/api/admin/ingest
```

Or run everything in one container, with the frontend served by the backend:

```bash
docker compose up --build                # http://localhost:8000
```

## API

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/themes`, `/api/themes/{id}` | Themes with scores, velocity and sentiment |
| GET | `/api/brief` | Daily macro brief |
| GET | `/api/heatmap` | Heat by region |
| GET | `/api/alerts` | Threshold alerts |
| GET | `/api/narratives` | Generated insights per theme |
| GET | `/api/calendar` | Economic data events |
| GET | `/api/search` | Article search |
| POST | `/api/chat` | Analyst AI question |
| POST | `/api/chain-reaction` | Chain reaction simulation |
| POST | `/api/admin/ingest` | Run the ingestion pipeline now |
| GET | `/api/admin/health`, `/api/admin/ingest-status` | Health and last run |

## Project structure

```
app/
  main.py               FastAPI app, routers, static frontend serving
  core/                 Settings and database session
  models/               SQLAlchemy models
  routers/              One file per API area
  services/
    ingestion.py        Fetching, storing, scoring, alerts, insights, brief
    nlp.py              Theme, region, sentiment and asset-class tagging
    scheduler.py        30-minute background job
frontend/
  src/MacroRadar.jsx    Dashboard UI
```

## Possible next steps

- More news sources beyond NewsAPI
- Embedding-based retrieval for the analyst chat
- Correlations computed from live price data
- Tests for the scoring and tagging logic

## License

[MIT](LICENSE)
