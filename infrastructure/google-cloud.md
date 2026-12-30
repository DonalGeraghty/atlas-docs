# Google Cloud infrastructure

Janus and Praxis source details refreshed 2026-12-30; cloud inventory and Nyx details retained from earlier review. This is the entry point for the cloud platform behind Nyx, Janus and Praxis. Application services run in europe-west1 (Belgium). The service account inventory and production configuration are owner-reported; source-confirmed workflow behavior is identified separately. Project IDs, credentials, personal identifiers and live sensitive configuration values are omitted.

## Infrastructure map

```mermaid
flowchart TD
    G[GitHub Actions] -->|OIDC| W[Workload Identity Federation]
    W -->|Short-lived credentials| D[github-deployer]
    D --> R[Artifact Registry]
    D --> C[Cloud Run revisions]
    R --> C
    C --> N[Nyx / frontend runtime]
    C --> J[Janus / backend runtime]
    C --> P[Praxis / MCP runtime]
    B[Browser] --> N
    B -->|REST / JWT| J
    X[ChatGPT] -->|Auth0 OAuth| P
    P -->|Scoped nutrition token| J
    J --> F[(Firestore)]
    J --> K[Cloud KMS]
    J -->|Impersonation| S[Sheets reader]
    S --> T[Google Sheets]
    M[Secret Manager] --> P
    Q[Cloud Scheduler] --> J
    C -. Logs and metrics .-> L[Cloud Logging / Monitoring]
```

## Service catalogue

| Product | Role in the ecosystem | Evidence/status |
| --- | --- | --- |
| Cloud Run | Hosts three independently deployable containers; HTTPS, revisions and scaling | Workflow source; owner-reported deployments |
| Artifact Registry | Stores Docker images tagged by commit SHA | Workflow source |
| Cloud Firestore | Persistent account data, nutrition, habits, settings and legacy finance rule history | Janus source |
| Cloud KMS | Encrypts/decrypts account-specific AI provider credentials | Janus source and workflow |
| Secret Manager | Injects Praxis upstream credential and historical private-test credential | Owner-reported setup |
| Cloud Scheduler | Triggers periodic Janus Web Push processing | Existing design; current job state unverified |
| IAM | Service identities and resource-level authorization | Workflow and setup scripts; live grants unverified |
| Workload Identity Federation / Security Token Service | Exchanges trusted GitHub OIDC identity for temporary Google credentials | Workflow source; owner-reported provider |
| IAM Service Account Credentials API | Enables keyless Sheets reader impersonation | Setup script |
| Google Sheets API | Reads approved finance workbook; no ledger writes | Janus source/admin CLI |
| Google Cloud Go Firestore SDK | Server-side Firestore access; not a separate database | Janus source |
| Cloud Logging | Cloud Run request/container diagnostics; application logs | Platform capability; retention and exclusions unverified |
| Cloud Monitoring | Cloud Run metrics and potential alerts | Platform capability; custom alert configuration unverified |
| Service Usage | Enables required Google APIs during provisioning | Setup scripts |
| Cloud Build | Used historically for source deployments/bootstrap; not the current image-build pipeline | Historical setup; current usage unverified |

Google Sheets is an external Google Workspace data source, not a second Cloud Firestore database. Auth0, GitHub Actions and AI providers are external services, not Google Cloud products. This catalogue is not a live list of every enabled API, billing resource or managed service agent.

## Cloud Run services

| Service | Container | Runtime identity | Deployment behavior |
| --- | --- | --- | --- |
| nyx | React/Vite static build served by nginx, port 8080 | nyx-ui-runtime | Deploy image and explicit runtime identity; startup/liveness /health probes |
| janus-api | Go REST API, port 8080 | janus-api | Deploy image with application environment configuration and explicit identity; /health smoke test |
| praxis-mcp | Go MCP SDK, stateless HTTP, port 8080 | praxis-mcp-runtime | Update existing image only; preserve runtime configuration and invocation policy |

Nyx and Janus workflows configure 512 MiB, 1 CPU and maximum 10 instances. Nyx explicitly sets minimum 0; Janus sets a 300-second timeout. Praxis initial owner-reported provisioning used 512 MiB, 1 CPU and 0–2 instances; current configuration must be checked in Cloud Run. These are configuration observations, not performance or availability guarantees.

Nyx and Janus allow network-level public invocation; Janus protects account routes with application authentication. Praxis was intentionally made externally invokable for OAuth clients; its application-level gate must remain enabled. Public invocation does not mean public access to nutrition records.

## Detailed references

- [Service accounts and IAM](service-accounts.md): six identities, grants, trust boundaries and retirement.
- [Firestore and database operations](firestore.md): physical paths, data lifecycle, indexes, backups and cost considerations.
- [Cloud deployment and configuration](cloud-deployment.md): image repositories, federation, variables, secrets, revisions and verification.
- [Cloud operations](cloud-operations.md): monitoring, billing, recovery and inventory checks.

Shared reference: [CI/CD](../deployments/ci-cd.md), [authentication](../security/authentication.md), [data ownership](../architecture/data.md), [operations](../runbooks/operations.md).

Sources: [Nyx workflow](https://github.com/DonalGeraghty/nyx-ui/blob/main/.github/workflows/deploy-gcp.yml), [Janus workflow](https://github.com/DonalGeraghty/janus-api/blob/main/.github/workflows/deploy.yml), [Praxis workflow](https://github.com/DonalGeraghty/praxis-mcp/blob/main/.github/workflows/deploy.yml), [Sheets provisioning](https://github.com/DonalGeraghty/janus-api/blob/a8a3cfa901239699afa9914563db7660120fef69/internal/app/admin.go). Live inventory and historical setup are owner-reported.
