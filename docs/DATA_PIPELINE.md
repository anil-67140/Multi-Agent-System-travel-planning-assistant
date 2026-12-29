# Data pipeline

[← Back to README](../README.md)

```mermaid
flowchart LR
    FL[Flight estimator] --> C
    HS[Web search and<br/>LLM extraction] --> C
    FX[Exchange-rate APIs] --> C
    WX[Open-Meteo] --> IT
    C[Convert to<br/>trip currency] --> P{Price<br/>plausible?}
    P -->|No| D[Drop and add a note]
    P -->|Yes| OP[Rank and budget]
    OP --> IT[Itinerary]
    IT --> V{Passes<br/>validation?}
    V -->|No| R[Send errors back<br/>to the model]
    R --> IT
    V -->|Yes| OK[Ready for approval]
```

Repairs are limited. If the plan still fails, the run is marked failed.

| Data | Source | Fallback |
|---|---|---|
| Flights | Distance-based estimator | Skipped with a note if no airport or origin |
| Hotels | Tavily search, price and URL required | Typical regional rates, flagged as estimates |
| Weather | Open-Meteo forecast or typical climate | Plan continues with a note |
| Exchange rates | open.er-api.com, then Frankfurter | Static table, flagged as approximate |

Data carries a source record with its provider, origin (`live`, `cached` or `estimate`) and retrieval time.

The itinerary checks cover overlaps, day count, dates, pace, meals, currency, arrival buffer and weather.
