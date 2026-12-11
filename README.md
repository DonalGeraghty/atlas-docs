# Atlas

**The technical map of my personal technology ecosystem.**

Atlas is the central documentation hub for the applications, architecture, infrastructure, integrations and engineering decisions behind Nyx, Janus, Praxis and future projects. Application repositories own their implementation; Atlas explains how the pieces fit together.

## System landscape

| Project | Responsibility | Repository |
| --- | --- | --- |
| Nyx | Unified personal management interface for nutrition, habits and finance | [nyx-ui](https://github.com/DonalGeraghty/nyx-ui) |
| Janus | Shared backend, authentication, business logic and data access | [janus-api](https://github.com/DonalGeraghty/janus-api) |
| Praxis | Read-only Model Context Protocol gateway for external AI clients | [praxis-mcp](https://github.com/DonalGeraghty/praxis-mcp) |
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
| Backend | Python, Flask, REST APIs |
| MCP integration | Python, FastMCP, HTTP transport |
| Storage | Google Cloud Firestore; Google Sheets for the authoritative finance workbook |
| AI | OpenAI, Anthropic and Mistral provider integrations |
| Identity | Application bearer sessions, Auth0 OAuth, JWT validation |
| Cloud | Google Cloud Run, Artifact Registry, Secret Manager, Cloud KMS, IAM |
| Delivery | GitHub Actions, Docker, Workload Identity Federation |
| Testing | Vitest, ESLint, Python automated tests and CI |

## Capabilities

- **Nutrition:** meal analysis, reviewed logging, calorie and protein totals, history, charts and export.
- **Habits:** habit management, check-ins, streaks and calendars.
- **Finance:** read-only workbook import, transaction ledger, deterministic accounting rules, cash-flow analysis and AI-assisted questions. Google Sheets remains the authoritative source.
- **External AI access:** Praxis currently exposes nutrition tools only: today's nutrition, a selected day's entries and bounded daily history. Missing records do not imply fasting.
- **Account management:** shared authentication, account settings and encrypted per-user AI credentials.

Finance and habit tools for external MCP clients are potential extensions, not currently documented as implemented.

## Infrastructure and security principles

- Use dedicated runtime identities and keyless GitHub deployment authentication.
- Restrict IAM grants to the resources each workload needs.
- Keep production credentials in appropriate secret storage, never Git.
- Keep private workbooks and personal records out of documentation and test fixtures.
- Separate frontend sessions from external AI authorization; enforce account ownership and least privilege at the backend.
- Treat deployment workflows as delivery mechanisms, not unrestricted infrastructure administrators.
- Verify authentication failures, deployment success and core user flows after infrastructure changes.

A December 2026 migration introduced keyless deployments for Nyx, Janus and Praxis. Legacy service accounts were subsequently removed according to the owner's console inventory. Full post-removal regression evidence and current IAM permissions remain to be verified. Some application README deployment instructions describe older configurations; inspect the current workflow and live cloud configuration before operating production.

## Documentation roadmap

Atlas starts with this overview. The following sections are intended to grow as the ecosystem evolves.

| Section | Planned coverage |
| --- | --- |
| Architecture | System boundaries, diagrams, request flows, data ownership |
| Applications | Nyx, Janus, Praxis and future services |
| Infrastructure | Cloud Run, IAM, Firestore, Artifact Registry, deployment identities |
| Security | Authentication, authorization, secret handling, key rotation |
| Technology | Frameworks, dependencies, APIs and development standards |
| Deployments | CI/CD, environments, configuration, rollback |
| Integrations | AI providers, MCP, Google Sheets and future connectors |
| Runbooks | Troubleshooting, recovery and operational checklists |
| Decisions | Architectural decision records and trade-offs |
| Events | Dated cross-project changes and migration notes |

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

Initial overview: December 2026.
