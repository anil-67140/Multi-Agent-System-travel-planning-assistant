# ✈️ TripMate: Multi-Agent Travel Planner

Describe a trip in plain words. TripMate checks the request, gathers flights, hotels, weather and exchange rates in parallel, builds a validated day-by-day itinerary, and waits for your approval.

[![CI](https://github.com/anil-67140/Multi-Agent-System-travel-planning-assistant/actions/workflows/ci.yml/badge.svg)](https://github.com/anil-67140/Multi-Agent-System-travel-planning-assistant/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/Python-3.12%2B-3776AB?logo=python&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-workflow-1C3C3C)
![FastAPI](https://img.shields.io/badge/API-FastAPI-009688?logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/DB-PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

It runs on free tiers: Groq and Gemini through LiteLLM, Open-Meteo for weather, and free exchange-rate APIs.

## How it works

```mermaid
flowchart LR
    U([Trip request]) --> G[Guardrail] --> I[Intake]
    I --> F[Flights] & H[Hotels] & W[Weather] & X[Exchange rates]
    F & H & W & X --> A[Validate] --> O[Optimise] --> B[Budget] --> IT[Itinerary<br/>validate and repair]
    IT --> HA{{Your approval}}
    HA -->|approve| D([Final plan])
    HA -->|request changes| IT
```

**The model reads and writes; code calculates.** The LLM screens the request, extracts trip details and hotel facts, and drafts the itinerary. Money, dates, ranking and validation are deterministic Python.

## Highlights

| Area | What it does |
|---|---|
| Honest data | Flight prices are labelled estimates. Web hotel prices are kept only with a source URL from the search results |
| Human in the loop | Approval is tied to an itinerary version and protected against double submission |
| Reliability | Timeouts, retries, circuit breakers, bulkheads, caching and graceful degradation |
| Planning | Pareto ranking over cost, travel time and quality, with alternatives and learned preferences |
| Security | JWT auth, account lockout, rate limits, body-size cap, log redaction |
| Quality | Automated tests, 16 golden evaluation cases, CI with a regression gate |
| Observability | Structured logs, Prometheus metrics and alerts, optional Langfuse tracing |

## Documentation

| Page | What it covers |
|---|---|
| [Architecture](docs/ARCHITECTURE.md) | Components, layers and design choices |
| [Agent flow](docs/AGENT_FLOW.md) | Every node and where the workflow can stop |
| [Data pipeline](docs/DATA_PIPELINE.md) | Where each figure comes from and how it is checked |
| [Plan lifecycle](docs/PLAN_LIFECYCLE.md) | Statuses and the approval sequence |
| [Data model](docs/DATA_MODEL.md) | Database tables |
| [Reliability](docs/RELIABILITY.md) | Failure handling and model fallback |
| [Deployment](docs/DEPLOYMENT.md) | Docker Compose services and CI/CD |
| [Decision records](docs/adr) | Why the main choices were made |
| [Runbook](docs/RUNBOOK.md) | Operating and troubleshooting |
| [Security](SECURITY.md) | Controls and what is not covered |

## Quick start

You need Python 3.12+ and a free key from [Groq](https://console.groq.com) or [Google AI Studio](https://aistudio.google.com).

```bash
git clone https://github.com/anil-67140/Multi-Agent-System-travel-planning-assistant.git
cd Multi-Agent-System-travel-planning-assistant

python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -e ".[dev,sqlite]"

cp .env.example .env               # add GROQ_API_KEY and/or GEMINI_API_KEY
tripmate-api
```

Open <http://localhost:8000> for the interface and `/docs` for the API. This mode uses SQLite and in-memory checkpoints, so no other services are needed. `TAVILY_API_KEY` is optional and enables live hotel search.

Full stack with PostgreSQL, Redis and two workers:

```bash
docker compose up --build
```

## Testing

```bash
pip install -e ".[dev,scale,observability]"
make test                    # tests with coverage
make eval                    # golden cases and regression gate, no API keys
make lint typecheck security
```

## Evaluation

The committed baseline passes 16 of 16 golden cases with a mean score of 92.6 out of 100. These runs are offline: they test the code around the model, **not** the live model's quality.

## Tech stack

LangGraph · LiteLLM · FastAPI · Gradio · Pydantic · SQLAlchemy · Alembic · PostgreSQL · Redis and ARQ · Prometheus · Docker · GitHub Actions

## Limitations

- There is no free real-time flight price API, so flights are distance-based estimates.
- Without a Tavily key, hotels show typical regional rates.
- The default in-process queue loses waiting jobs on restart. Use the Redis queue for durability.
- No e-mail verification, password reset or MFA.

## License

[MIT](LICENSE)
