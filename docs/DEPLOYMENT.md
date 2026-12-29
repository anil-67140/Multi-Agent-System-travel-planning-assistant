# Deployment

[← Back to README](../README.md)

## Docker Compose

```mermaid
flowchart TB
    U([Browser]) -->|port 8000| API[api]
    API --> PG[(postgres)]
    API --> RD[(redis)]
    RD --> W[worker x 2]
    W --> PG
    M[migrate] -->|runs first| PG
    PR[prometheus<br/>profile: obs] -.-> API
    LL[litellm<br/>profile: gateway] -.-> X[(Model providers)]
```

## CI/CD

```mermaid
flowchart LR
    P[Push to main] --> L[Lint and types]
    L --> T[Tests and eval gate]
    P --> S[Security scans]
    T --> I[Build, scan and<br/>smoke test image]
    S --> I
    I --> D[Deploy to Render]
```

CodeQL runs as a separate workflow. Deployment needs the `RENDER_DEPLOY_HOOK_URL` secret and the `PRODUCTION_URL` variable. `render.yaml` describes the Render service.
