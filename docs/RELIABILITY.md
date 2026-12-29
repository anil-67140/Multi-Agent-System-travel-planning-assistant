# Reliability

[← Back to README](../README.md)

## Data calls

```mermaid
flowchart LR
    A[Node] --> C{Cached?}
    C -->|Yes| R[Return cached]
    C -->|No| B[Bulkhead] --> RT[Retry with backoff] --> CB[Circuit breaker] --> TO[Timeout] --> P[(Provider)]
    P -->|success| R2[Cache and return]
    P -->|final failure| D[Degrade and<br/>record the error]
```

Defaults: 10 s timeout, 3 attempts, breaker opens after 5 failures for 30 s.

## Model calls

```mermaid
flowchart LR
    T[Task] --> Q{Tier}
    Q -->|smart| S1[Groq gpt-oss-120b] -->|fails| S2[Gemini 3.8 Flash]
    Q -->|fast| F1[Groq gpt-oss-20b] -->|fails| F2[Gemini 3.5 Flash-Lite]
```

A fallback needs keys for both providers. Model names can be changed with `TRIPMATE_LLM_SMART_MODELS` and `TRIPMATE_LLM_FAST_MODELS`.
