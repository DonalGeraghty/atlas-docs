# Atlas

**The technical map of my personal technology ecosystem.**

Atlas documents how Nyx, Janus, Praxis and Olympus fit together. It tracks architecture, infrastructure, integrations, operations and engineering decisions across the ecosystem. Each project maintains its own implementation and local setup instructions.

## System landscape

| Project | Responsibility | Repository |
| --- | --- | --- |
| Nyx | Unified personal management interface for nutrition, habits and finance | [nyx-ui](https://github.com/DonalGeraghty/nyx-ui) |
| Janus | Shared backend, authentication, business logic and data access | [janus-api](https://github.com/DonalGeraghty/janus-api) |
| Praxis | Read-only Model Context Protocol gateway for external AI clients | [praxis-mcp](https://github.com/DonalGeraghty/praxis-mcp) |
| Olympus | [Infrastructure as code and adoption status](infrastructure/olympus.md) | [olympus-infra](https://github.com/DonalGeraghty/olympus-infra) |
| Atlas | Cross-project architecture and engineering documentation | [atlas-docs](https://github.com/DonalGeraghty/atlas-docs) |

## Architecture

```mermaid
flowchart TD
    U[User] --> N[Nyx frontend]
    N --> J[Janus API]
    C[ChatGPT / MCP client] --> P[Praxis MCP]
    C -. OAuth authorization .-> A[Auth0]
    A -. Signed access token .-> C
    P -->|Scoped nutrition API| J
    J --> F[(Firestore)]
    J -->|Read-only| S[Google Sheets]
    J --> L[AI providers]
    J --> K[Cloud KMS]
    G[GitHub Actions] -->|OIDC / Workload Identity Federation| R[Google Cloud]
    R --> D[Artifact Registry]
    D --> H[Cloud Run]
    H -. Hosts .-> N
    H -. Hosts .-> J
    H -. Hosts .-> P
    M[Secret Manager] -. Runtime secrets .-> P
```

Nyx is the user-facing interface. Janus owns application data and enforces account boundaries. Praxis exposes a deliberately narrow, authenticated read-only interface rather than granting an AI client direct database access.

## Technology stack

| Layer | Technologies |
| --- | --- |
| Frontend | React, JavaScript, Vite, nginx |
| Backend | Go 1.26.5, net/http, REST APIs |
| MCP integration | Go 1.26.5, official MCP Go SDK, stateless Streamable HTTP |
| Storage | Google Cloud Firestore; Google Sheets for the authoritative finance workbook |
| AI | OpenAI, Anthropic and Mistral provider integrations |
| Identity | Application bearer sessions, Auth0 OAuth, JWT validation |
| Cloud | Google Cloud Run, Artifact Registry, Secret Manager, Cloud KMS, IAM |
| Infrastructure as code | Terraform, Google provider, mocked infrastructure tests |
| Delivery | GitHub Actions, Docker, Workload Identity Federation |
| Testing | Vitest, ESLint, Go tests (race detector), Firestore emulator and CI |

## Capabilities

- **Nutrition:** text/image meal analysis, reviewed logging, calorie and protein totals, history, charts and export.
- **Habits:** habit management, check-ins, streaks and calendars.
- **Finance:** read-only workbook import, transaction ledger, deterministic sums of recorded ledger classifications, cash-flow analysis and AI-assisted questions. Google Sheets remains the authoritative source.
- **External AI access:** Praxis currently exposes nutrition tools only: today's nutrition, a selected day's entries and bounded daily history. Missing records do not imply fasting.
- **Account management:** shared authentication, configurable workspace visibility and encrypted per-user AI credentials.

Finance and habit tools for external MCP clients are potential extensions, not currently documented as implemented.

## Infrastructure and security principles

- Use dedicated runtime identities and keyless GitHub deployment authentication.
- Restrict IAM grants to the resources each workload needs.
- Keep production credentials in appropriate secret storage, never Git.
- Keep private workbooks and personal records out of documentation and test fixtures.
- Separate frontend sessions from external AI authorization; enforce account ownership and least privilege at the backend.
- Treat deployment workflows as delivery mechanisms, not unrestricted infrastructure administrators.
- Verify authentication failures, deployment success and core user flows after infrastructure changes.

A December 2026 migration introduced keyless deployments for Nyx, Janus and Praxis. Legacy service accounts were subsequently removed according to the owner's console inventory. Full post-removal regression evidence and current IAM permissions remain to be verified. All three main-branch deployment workflows now use federation without a persistent-key fallback. Janus and Praxis are now implemented in Go; their reviewed main-branch deployment runs completed successfully on 26 and 29 December respectively. See [release evidence](deployments/ci-cd.md#reviewed-release-evidence) for the exact commits and remaining checks. Live cloud configuration and end-to-end connector authorization still require verification.

## Documentation index

| Section | Reference |
| --- | --- |
| Olympus | [Terraform scope, ownership and adoption evidence](infrastructure/olympus.md) |
| Architecture | [System architecture](architecture/system.md) · [Data ownership and storage](architecture/data.md) |
| Applications | [Nyx](applications/nyx.md) · [Janus](applications/janus.md) · [Praxis](applications/praxis.md) |
| Google Cloud | [Service catalogue and architecture](infrastructure/google-cloud.md) · [Service accounts and IAM](infrastructure/service-accounts.md) · [Firestore](infrastructure/firestore.md) · [Cloud deployment](infrastructure/cloud-deployment.md) · [Cloud operations and costs](infrastructure/cloud-operations.md) |
| Security | [Authentication and credential boundaries](security/authentication.md) |
| Technology | [Full-stack inventory](technology/stack.md) |
| Deployments | [CI/CD and release flow](deployments/ci-cd.md) · [GitHub Actions, Docker and federated authentication](deployments/github-actions.md) |
| Integrations | [MCP and Auth0 setup](integrations/mcp.md) · [Auth0 settings explained](integrations/auth0-setup.md) · [Finance and AI](integrations/finance.md) |
| Operations | [Troubleshooting, verification and recovery](runbooks/operations.md) |
| Decisions | [Architecture decision records](decisions/README.md) |
| Events | [January 2027 changes](events/2027-01.md) · [December 2026 changes](events/2026-12.md) |
| Planning | [Roadmap and open verification tasks](roadmap.md) |
| AI-assisted development | [Agent instructions](AGENTS.md) |

## Working with Atlas

1. Read Atlas before making cross-service architectural changes.
2. Check the relevant application's current code, tests and workflows for implementation details.
3. Record significant design decisions and changes in Atlas alongside the implementation PR.
4. Distinguish verified production state, source-code behavior, owner-reported changes and proposals.
5. Keep documentation concise, link to authoritative source files and avoid duplicating entire application READMEs.

Atlas is a living technical reference, not a deployment target. This public overview intentionally excludes private operational identifiers, credentials, personal data and detailed access policies.

## Source references

- [Nyx documentation](https://github.com/DonalGeraghty/nyx-ui/blob/main/README.md)
- [Janus documentation](https://github.com/DonalGeraghty/janus-api/blob/main/README.md)
- [Praxis documentation](https://github.com/DonalGeraghty/praxis-mcp/blob/main/README.md)

Olympus scope reviewed 2026-12-31. Janus and Praxis reviewed 2026-12-30. Nyx-specific implementation was not re-audited.
