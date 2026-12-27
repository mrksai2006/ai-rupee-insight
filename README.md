# Ai Rupee Radar Insight

Turn messy Indian bank statements into a categorized spending dashboard, recurring-payment list, and plain-language insights.

![RupeeRadar spending dashboard](docs/screenshots/dashboard.png)

## Features

- **Upload & parse** — HDFC CSV, ICICI CSV, generic CSV (`Date`, `Description`, `Debit`/`Credit`), and Excel (`.xlsx`). Bank detection is automatic.
- **Clean & categorize** — UPI/NEFT/IMPS strings are normalized; transactions are categorized by rule + merchant dictionary, with a Groq LLM fallback (`llama-3.3-70b-versatile`) for unknown descriptions.
- **Recurring detection** — finds monthly subscriptions, EMIs, rent, and SIPs with frequency, typical amount, and confidence.
- **Dashboard** — income / spend / savings cards, category chart, monthly trend, transaction table with category override (totals refresh live).
- **Insights** — template-based findings (largest category, biggest transaction, savings) plus optional LLM narrative insights.
- **Export** — shareable HTML report and PDF (WeasyPrint).
- **Privacy** — uploads are parsed in memory and deleted; analysis data expires after 72 hours (configurable) and can be deleted on demand.

| Recurring payments | Insights |
| --- | --- |
| ![Recurring payments](docs/screenshots/recurring.png) | ![Insights](docs/screenshots/insights.png) |

## Tech stack

| Layer | Technology |
| --- | --- |
| Backend | Python 3.12, FastAPI, SQLAlchemy, SQLite (local) / PostgreSQL (production) |
| Parsing | pandas, openpyxl |
| LLM | Groq (`llama-3.3-70b-versatile`) — optional; rules-only works without a key |
| Reports | Jinja2, WeasyPrint |
| Frontend | React 18, TypeScript, Vite, Tailwind CSS, Recharts |
| Deploy | Docker Compose (local), Railway (API), Vercel (frontend) |

## Setup and run

Requires Python 3.12+ and Node.js 18+.

### 1. Environment

```bash
cp .env.example .env
# optional: set GROQ_API_KEY for LLM categorization and narrative insights
```

### 2. Docker Compose (recommended)

```bash
docker compose up --build
```

- Frontend: http://localhost:5173
- API: http://localhost:8000
- Health: http://localhost:8000/api/v1/health

### 3. Local development (without Docker)

**Backend:**

```bash
cd backend
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

**Frontend** (second terminal):

```bash
cd frontend
npm install
npm run dev
```

Set `VITE_API_URL=http://localhost:8000` in `frontend/.env.local` if the API is not on the default.

### Try it with sample data

Upload one of the fixtures from `backend/tests/fixtures/` (for example `hdfc_with_emi.csv`) on the home page. The generic starter format is in [`docs/sample-statement-template.csv`](docs/sample-statement-template.csv).

### Tests

```bash
cd backend
pytest
```

## How it works

```
Upload (CSV/XLSX)
   │
   ▼
Parser registry ──► HDFC / ICICI / Generic / Excel parser
   │
   ▼
Cleaner (normalize UPI/NEFT/IMPS, merchant extraction)
   │
   ▼
Categorizer (regex rules → merchant dictionary → Groq LLM fallback)
   │
   ▼
Recurring detector (monthly patterns, confidence)
   │
   ▼
Metrics + Insights (templates, optional LLM narrative)
   │
   ▼
SQLite/Postgres ──► FastAPI ──► React dashboard + HTML/PDF report
```

- **Amounts** are signed: debits negative, credits positive.
- **Dates** are ISO 8601 (`YYYY-MM-DD`).
- **Categories:** Food, Travel, Shopping, Bills, EMI, Subscriptions, Salary, Rent, Investments, Other.
- **LLM guards** (`backend/app/services/llm_limits.py`): per-upload transaction cap, request token cap, and an upload time budget tuned for Groq's free tier (1K TPM). Without a key, categorization is rule-only.

Design details: [architecture](docs/architecture.md) · [context](docs/context.md) · [edge cases](docs/edge-cases.md) · [implementation plan](docs/implementation-plan.md).

## Project structure

```text
ai-rupee-insight/
├── backend/
│   ├── app/
│   │   ├── api/routes/        # health, upload, sessions (analytics, insights, recurring, report)
│   │   ├── parsers/           # hdfc, icici, generic, excel, registry
│   │   ├── pipeline/          # cleaner, categorizer, recurring, metrics, insights
│   │   ├── services/          # pipeline orchestration, LLM, report, session lifecycle
│   │   ├── models/            # SQLAlchemy models (session, transaction, recurring group, analysis)
│   │   ├── schemas/           # Pydantic request/response models
│   │   ├── templates/         # HTML report template
│   │   └── data/merchants.json
│   ├── tests/                 # 48 tests + HDFC/ICICI/generic CSV fixtures
│   ├── Dockerfile, railway.toml, requirements.txt
├── frontend/
│   └── src/
│       ├── pages/             # HomePage (upload), AnalysisPage (dashboard tabs)
│       ├── components/        # FileUpload, SummaryCards, charts, tables, ReportExport
│       └── api/client.ts
├── docs/                      # architecture, context, edge cases, plan, screenshots
├── docker-compose.yml
└── .env.example
```

### API

| Method | Route | Purpose |
| --- | --- | --- |
| `GET` | `/api/v1/health` | Service + LLM status |
| `POST` | `/api/v1/upload` | Upload statement, run pipeline |
| `GET` / `DELETE` | `/api/v1/sessions/{id}` | Session status / delete all data |
| `GET` | `/api/v1/sessions/{id}/analytics` | Totals, top categories, monthly spend |
| `GET` | `/api/v1/sessions/{id}/transactions` | Paginated cleaned transactions |
| `PATCH` | `/api/v1/sessions/{id}/transactions/{txn_id}` | Override category, recompute analytics |
| `GET` | `/api/v1/sessions/{id}/recurring` | Detected recurring groups |
| `GET` | `/api/v1/sessions/{id}/insights` | Template + LLM insights |
| `GET` | `/api/v1/sessions/{id}/report?format=html\|pdf` | Download report |

## Environment variables

See [`.env.example`](.env.example) for all keys. Main ones:

| Variable | Required | Default | Purpose |
| --- | --- | --- | --- |
| `GROQ_API_KEY` | No | — | Enables LLM categorization + narrative insights |
| `DATABASE_URL` | No | `sqlite:///./data/rupee_radar.db` | SQLite path or PostgreSQL URL |
| `CORS_ORIGINS` | No | `http://localhost:5173,http://localhost:3000` | Comma-separated allowed origins |
| `SESSION_TTL_HOURS` | No | `72` | Auto-expire analysis data |
| `MAX_UPLOAD_SIZE_MB` | No | `10` | Upload size cap |

## Deployment

- **API on Railway:** create a project from this repo with root directory `backend/`, add the PostgreSQL plugin, set `DATABASE_URL`, `CORS_ORIGINS`, `GROQ_API_KEY` (and optionally `SESSION_TTL_HOURS`, `MAX_UPLOAD_SIZE_MB`). Health check: `/api/v1/health`.
- **Frontend on Vercel:** root directory `frontend/`, framework Vite, build `npm run build`, output `dist`, set `VITE_API_URL` to the Railway URL. `frontend/vercel.json` handles SPA routing.

## License

MIT — see [LICENSE](LICENSE).
