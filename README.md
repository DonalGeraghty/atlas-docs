# Atlas

Atlas is the shared reference for Nyx, Janus, Praxis and Olympus. Start with the [system architecture](architecture/system.md) for how they fit together.

| Project | Role | Repository |
| --- | --- | --- |
| [Nyx](applications/nyx.md) | Browser app for nutrition, habits and finance | [nyx-ui](https://github.com/DonalGeraghty/nyx-ui) |
| [Janus](applications/janus.md) | Account API, business logic and data access | [janus-api](https://github.com/DonalGeraghty/janus-api) |
| [Praxis](applications/praxis.md) | Read-only nutrition access for external MCP clients | [praxis-mcp](https://github.com/DonalGeraghty/praxis-mcp) |
| [Olympus](infrastructure/olympus.md) | Terraform, cloud configuration and drift checks | [olympus-infra](https://github.com/DonalGeraghty/olympus-infra) |

## Find what you need

| Subject | Reference |
| --- | --- |
| Data and access | [Data ownership](architecture/data.md) · [Authentication](security/authentication.md) · [Firestore](infrastructure/firestore.md) |
| Integrations | [Praxis and MCP](integrations/mcp.md) · [Auth0 setup](integrations/auth0-setup.md) · [Finance and AI](integrations/finance.md) |
| Releases and infrastructure | [Cloud Run releases](infrastructure/cloud-deployment.md) · [Google Cloud services](infrastructure/google-cloud.md) · [GitHub federation](deployments/github-actions.md) · [IAM](infrastructure/service-accounts.md) |
| Operations and recovery | [Runbook](runbooks/operations.md) · [Costs and monitoring](infrastructure/cloud-operations.md) · [Terraform recovery](infrastructure/olympus.md#cloud-recovery) |
| History and follow-ups | [Decisions](decisions/README.md) · [December 2026](events/2026-12.md) · [January 2027](events/2027-01.md) · [Roadmap](roadmap.md) |

Use the application READMEs for local setup and the manifests for exact dependency versions. See [Atlas maintenance instructions](AGENTS.md) for documentation changes.
