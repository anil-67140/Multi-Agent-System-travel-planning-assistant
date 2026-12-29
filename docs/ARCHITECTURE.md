# Architecture

[← Back to README](../README.md)

```mermaid
flowchart TB
    UI[Gradio UI] -->|HTTP and JWT| API[FastAPI]
    API --> SVC[PlanService]
    SVC -->|enqueue| Q[(Queue<br/>in-process or Redis)]
    Q --> W[Worker]
    W --> G{{LangGraph workflow}}
    G --> LLM[LiteLLM gateway]
    G --> TB[Toolbelt]
    TB --> EXT[(Weather, rates,<br/>web search, flight estimator)]
    LLM --> M[(Groq and Gemini)]
    SVC --> DB[(Database)]
    G --> CP[(Checkpoints)]
```

## Layers

Dependencies point downward.

| Layer | Responsibility |
|---|---|
| `api/`, `ui/`, `jobs/` | HTTP, Gradio, queue consumers |
| `services/` | Use cases: state machine, idempotency, ownership |
| `graph/`, `agents/` | Workflow topology and node functions |
| `llm/`, `providers/` | Adapters for models and external data |
| `optimizer/`, `validation/` | Pure logic: ranking, budget, checks |
| `resilience/` | Retry, breaker, bulkhead, cache, rate limit |
| `schemas/`, `domain/` | Models such as Money and TripRequest |

The pure layers import no web, database or workflow framework, so most tests run in seconds without a network.

## Design choices

- **Code does the arithmetic.** Model output is validated and never trusted for totals.
- **Parallel nodes write separate keys.** Shared lists are merged by a reducer.
- **The approval node only interrupts.** LangGraph re-runs an interrupted node on resume, so it has no side effects.
- **Each edit starts a new run.** The thread id is `plan_id:run_no`, so history is never rewritten.
- **The API keeps no session state.** Progress is stored in the database and streamed with server-sent events.
