# System architecture

Reviewed 2026-12-11. Source behavior checked against the application repositories; live settings are owner-reported unless explicitly noted.

```mermaid
flowchart LR
    B[Browser] -->|Janus session| N[Nyx]
    N -->|REST / JWT| J[Janus]
    C[ChatGPT] -->|OAuth bearer| P[Praxis MCP]
    C -. Authorization .-> A[Auth0]
    P -->|Independent nutrition token| J
    J --> F[(Firestore)]
    J -->|Impersonated read-only identity| S[Google Sheets]
    J --> K[Cloud KMS]
    J --> L[AI provider APIs]
    Q[Cloud Scheduler] -->|Reminder trigger| J
    M[Secret Manager] -. Upstream credential .-> P
```

Nyx is a static React application, served by nginx. Its browser-side code sends requests directly to Janus; the Nyx container is not a backend proxy. Janus is the shared Flask backend, with business logic separated from routes and persistence. Praxis is a stateless FastMCP adapter; it has no database and does not invoke an AI provider.

## Boundaries

| Component | Owns | Does not own |
| --- | --- | --- |
| Nyx | UI, session handling, input review, charts | Database credentials, provider secrets, accounting authority |
| Janus | Account identity, validation, storage, totals, provider calls | Authoritative finance workbook, MCP OAuth |
| Praxis | MCP tools and external client authorization | Normal account sessions, data storage, mutation |
| Auth0 | External OAuth identity and signed access tokens | Janus account data |
| Atlas | Cross-project documentation | Application runtime or deployment |

## Data flows

1. Nutrition: user submits meal for analysis, reviews estimates, explicitly logs entry; Janus persists account-owned records. Praxis reads only existing records.
2. Habits: Nyx changes schedules/check-ins through Janus; transactional state and dated records are separate.
3. Finance: Janus imports an approved workbook through an impersonated read-only identity, validates rows and sums the recorded ledger classifications without applying rules; entry/reconciliation assistants apply policy before logging. AI can query scoped calculated evidence.
4. MCP: client obtains an Auth0 token, Praxis validates it, then uses its own upstream Janus token. The external client never receives the upstream credential.

See [data model](data.md), [security](../security/authentication.md), [delivery](../deployments/ci-cd.md).

Sources: [Nyx](https://github.com/DonalGeraghty/nyx-ui), [Janus](https://github.com/DonalGeraghty/janus-api), [Praxis](https://github.com/DonalGeraghty/praxis-mcp).
