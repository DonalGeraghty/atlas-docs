# System architecture

Reviewed 2027-01-01 against application source and release workflows. The diagram shows system relationships. The reminder trigger is a design that still needs a live check.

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
    Q[Cloud Scheduler] -. Reminder design .-> J
    M[Secret Manager] -. Session signing key .-> J
    M[Secret Manager] -. Upstream credential .-> P
```

Nyx is a static React application, served by nginx. Its browser-side code sends requests directly to Janus; the Nyx container is not a backend proxy. Janus is the shared Go REST backend, built on net/http with internal application, auth and ledger packages. Praxis is a standalone Go MCP SDK server using stateless Streamable HTTP; it has no database and does not invoke an AI provider.

## Boundaries

| Component | Owns | Does not own |
| --- | --- | --- |
| Nyx | UI, session handling, input review, charts | Database credentials, provider secrets, accounting authority |
| Janus | Account identity, validation, storage, totals, provider calls | Authoritative finance workbook, MCP OAuth |
| Praxis | MCP tools and external client authorization | Normal account sessions, data storage, mutation |
| Auth0 | External OAuth identity and signed access tokens | Janus account data |
| [Olympus](../infrastructure/olympus.md) | Terraform configuration, infrastructure tests and Cloud Run runtime settings for Nyx, Janus and Praxis | Application releases and secret payloads |
| Atlas | Cross-project documentation | Application runtime or deployment |

## Data flows

1. Nutrition: user submits text and/or a meal image for analysis through Janus to the selected vision-capable provider when applicable, reviews estimates and explicitly logs an entry; Janus persists account-owned records, not the image attachments. Praxis reads only existing records.
2. Habits: Nyx changes schedules/check-ins through Janus; transactional state and dated records are separate.
3. Finance: Janus imports an approved workbook through an impersonated read-only identity, validates rows and sums the recorded ledger classifications without applying rules; entry/reconciliation assistants apply policy before logging. AI can query scoped calculated evidence.
4. MCP: client obtains an Auth0 token, Praxis validates it, then uses its own upstream Janus token. The external client never receives the upstream credential.

See [data model](data.md), [security](../security/authentication.md), and [cloud delivery](../infrastructure/cloud-deployment.md).

Sources: [Nyx](https://github.com/DonalGeraghty/nyx-ui), [Janus source](https://github.com/DonalGeraghty/janus-api/blob/a8a3cfa901239699afa9914563db7660120fef69/README.md), [Praxis source](https://github.com/DonalGeraghty/praxis-mcp/blob/a48007ca73dcda3ced54705ba12a68bdae5ab7ed/README.md).
