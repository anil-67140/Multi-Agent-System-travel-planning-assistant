# Agent flow

[← Back to README](../README.md)

```mermaid
flowchart TB
    S([Start]) --> GR[guardrail]
    GR -->|blocked| E1([Stop: blocked])
    GR --> IN[intake]
    IN -->|details missing| E2([Stop: ask the traveller])
    IN -->|model unavailable| E3([Stop: failed])
    IN --> F[flights] & H[hotels] & W[weather] & X[fx]
    F & H & W & X --> AS[assemble] --> OP[optimize] --> BU[budget] --> IT[itinerary]
    IT -->|cannot validate| E4([Stop: failed])
    IT --> HA{{human_approval}}
    HA --> FIN[finalize]
    FIN -->|approved or revision limit| E5([Completed])
    FIN -->|revise| IT
```

| Node | Uses the LLM | Job |
|---|---|---|
| `guardrail` | Yes, after a regex check | Block off-topic requests and prompt injection |
| `intake` | Yes | Extract destination, dates, budget and preferences |
| `flights`, `weather`, `fx` | No | Fetch or estimate data |
| `hotels` | Yes | Extract hotels from search results |
| `assemble` | No | Convert currency and drop implausible prices |
| `optimize`, `budget` | No | Rank alternatives and total the costs |
| `itinerary` | Yes | Draft, validate and repair the plan |
| `finalize` | No | Complete the plan or send it back with feedback |

If the guardrail model is unavailable, the regex check still applies and the request continues.
