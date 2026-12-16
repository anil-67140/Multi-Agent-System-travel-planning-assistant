# TripMate - a multi-agent travel planner built like production software

A LangGraph workflow plans a trip end to end: it checks the request for safety, extracts trip details,
fetches flights, hotels, weather and exchange rates **in parallel**, validates every number, ranks
alternative itineraries with a multi-objective optimiser, drafts a day-by-day plan, validates and repairs
it, then **pauses for the traveller's approval** (state persisted in PostgreSQL) before finishing.

It runs entirely on **free tiers** (Groq + Gemini through a LiteLLM gateway, Open-Meteo, open.er-api.com).

```mermaid
flowchart LR
  UI[Gradio UI] -->|HTTP + JWT| API[FastAPI]
  API -->|enqueue| Q[(Job queue<br/>in-process or ARQ/Redis)]
  Q --> W[Worker]
  W --> G{{LangGraph workflow}}
  G --> GR[guardrail] --> IN[intake + resolver]
  IN --> F[flights] & H[hotels] & WX[weather] & FX[fx]
  F & H & WX & FX --> AS[assemble + validate] --> OP[optimise] --> BU[budget] --> IT[itinerary<br/>validate + repair loop]
  IT --> HA[[human approval<br/>interrupt]] --> FI[finalize]
  FI -. revise .-> IT
  G <--> CP[(PostgreSQL<br/>checkpoints)]
  API <--> DB[(PostgreSQL<br/>trips, versions,<br/>approvals, sources, events)]
  G --> LLM[LiteLLM Router<br/>Groq -> Gemini fallback]
  G --> TOOLS[Toolbelt: timeouts, retries,<br/>breakers, cache, bulkhead]
  API --> M[/metrics + logs + Langfuse/]
```

## What is interesting here

| Area | What was built | Where |
|---|---|---|
| Structured outputs | Pydantic v2 models for trip, search results, budget, itinerary; `Decimal` money with ISO-4217 exponents | `schemas/`, `domain/` |
| Data correctness | Date, currency, price-plausibility, time-zone, flight-duration and source-freshness validators | `validation/` |
| Honest data | Flight prices are *estimates* (no free real-time API exists) and labelled as such; hotel prices are only shown if found in a cited search result, otherwise typical regional rates are used and flagged | `providers/flights.py`, `agents/nodes.py` |
| Reliability | Timeouts, bounded retries with exponential backoff + jitter, circuit breakers, bulkheads, load shedding, single-flight cache, graceful degradation | `resilience/`, `providers/toolbelt.py` |
| Persistent workflow | PostgreSQL LangGraph checkpoints; a plan paused for approval survives restarts; resume is idempotent | `graph/`, `tests/integration/` |
| Security | scrypt + JWT (alg pinned), lockout, rate limits, strict input models, body-size cap, security headers, secret redaction, approvals bound to an itinerary version + `Idempotency-Key`, ownership checks that return 404 | `security/`, `api/`, `observability/redaction.py` |
| Planning | Pareto front over cost / travel time / quality, weighted utility, three alternatives, learned preferences | `optimizer/` |
| Evaluation | 16 golden cases, deterministic scorers (no LLM judge), regression gate against a committed baseline | `evals/`, `evals/datasets/` |
| Observability | Structured JSON logs with request/plan ids, Prometheus metrics + alert rules, Langfuse tracing via LiteLLM | `observability/`, `deploy/prometheus/` |
| Scale | Queue-based jobs (in-process or ARQ/Redis), stateless API, DB-backed SSE (works across replicas), Redis cache/limiter | `jobs/`, `docker-compose.yml` |
| CI/CD | Lint, mypy, tests on real Postgres + Redis, eval gate, bandit, pip-audit, gitleaks, trivy, image smoke test, CodeQL, deploy | `.github/workflows/` |

## Quick start

You need Python 3.12+ and one free key from [Groq](https://console.groq.com) or [Google AI Studio](https://aistudio.google.com).

```bash
python -m venv .venv && source .venv/bin/activate     # Windows: .venv\\Scripts\\activate
pip install -e ".[dev,sqlite]"
export GROQ_API_KEY=...                                # or GEMINI_API_KEY (Windows: set GROQ_API_KEY=...)
tripmate-api
```

Open <http://localhost:8000> (redirects to the UI at `/ui/`). Interactive API docs: `/docs`.
Dev mode uses SQLite and in-memory checkpoints in a single process, with no extra services.

Full stack (Postgres checkpoints + Redis queue + 2 workers):

```bash
cp .env.example .env            # add GROQ_API_KEY and/or GEMINI_API_KEY
docker compose up --build
```

### Troubleshooting

| Symptom | Cause / fix |
|---|---|
| `404` on `GET /` in the logs | Fixed: `/` now redirects to `/ui/`. Older versions only served `/ui/`. |
| Plan ends in `failed` immediately | No reachable LLM. Check `GROQ_API_KEY` / `GEMINI_API_KEY` and outbound network access. |
| `using in-memory checkpoints` warning | Expected in dev. Set `TRIPMATE_CHECKPOINT_POSTGRES_URL` for durable approvals. |

```bash
make test      # unit, workflow, service, API, contract, failure-path tests with coverage
make eval      # golden-case evaluation + regression gate (offline, deterministic, no keys)
make lint typecheck security
```

## Testing strategy

* **Unit** - money, schemas, validators, optimiser, resilience primitives, redaction, security, UI rendering.
* **Failure-path** - provider timeouts, 429s, bad JSON, open circuits, model returning garbage, queue overflow.
* **Workflow** - the real node functions driven end to end with scripted LLM/providers (guardrail, clarification, degradation, repair loop, approval/revision, edits).
* **Service** - ownership, idempotent approvals, stale-version rejection, retries, stale-run recovery, duplicate job delivery.
* **API** - auth/lockout, problem+json, rate limits, body limits, headers, metrics (`httpx` ASGI transport).
* **Contract** - the in-memory and SQL repositories must satisfy identical behaviour tests.
* **Integration** - Postgres checkpoint resume across a simulated restart (CI service container).
* **Evaluation** - golden cases and quality scoring (see `docs/ARCHITECTURE.md`).

## Free-tier model choices

Models are configuration, not code (`TRIPMATE_LLM_SMART_MODELS`, `TRIPMATE_LLM_FAST_MODELS`). Defaults:
Groq `gpt-oss-120b` / `gpt-oss-20b` with Gemini `3.8-flash` / `3.5-flash-lite` as automatic fallbacks. Note: Groq
retired `llama-3.3-70b-versatile` and `llama-3.1-8b-instant` for free/developer tiers on 2026-08-16, so the
previous version of this project could no longer run as-is.

## Docs

[Architecture](docs/ARCHITECTURE.md) - [Decision records](docs/adr) - [Runbook](docs/RUNBOOK.md) -
[Security](SECURITY.md) - [Interview guide](docs/INTERVIEW_GUIDE.md)
