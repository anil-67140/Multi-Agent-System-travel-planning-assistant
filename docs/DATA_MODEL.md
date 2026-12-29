# Data model

[← Back to README](../README.md)

```mermaid
erDiagram
    users ||--o| user_preferences : has
    users ||--o{ plans : owns
    plans ||--o{ itinerary_versions : keeps
    plans ||--o{ approvals : receives
    plans ||--o{ source_records : cites
    plans ||--o{ run_events : logs

    users {
        string id PK
        string email UK
        string password_hash
    }
    plans {
        string id PK
        string user_id FK
        string status
        int run_no
        decimal budget_amount
    }
    itinerary_versions {
        string plan_id FK
        int version
        json itinerary
    }
    approvals {
        string plan_id FK
        int itinerary_version
        bool approved
        string idempotency_key
    }
    run_events {
        string plan_id FK
        int seq
        string type
    }
```

Money columns use `Numeric`, not floating point. Itinerary versions are append-only. LangGraph checkpoint tables are managed separately by its PostgreSQL saver.
