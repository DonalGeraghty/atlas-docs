# Google Cloud infrastructure

Reviewed 2026-12-11. The owner operates one personal Google Cloud project, with application services in europe-west1. Project identifiers and live configuration values are intentionally omitted.

| Resource | Responsibility |
| --- | --- |
| Cloud Run: nyx | Static frontend, nginx, port 8080 |
| Cloud Run: janus-api | Flask API, port 8080 |
| Cloud Run: praxis-mcp | MCP HTTP endpoint, port 8080 |
| Artifact Registry | Separate image repositories for application deployments |
| Firestore | Account-owned persistent application data |
| Cloud KMS | Encryption/decryption of stored provider credentials |
| Secret Manager | Praxis runtime credentials |
| Cloud Scheduler | Periodic Janus Web Push dispatch |
| IAM / Workload Identity Federation | Runtime and deployment identity separation |

The application workflows deploy built Docker images, not new infrastructure. Provision IAM, registries, secrets, KMS and Scheduler separately. Preserve the existing KMS keyring when changing service identities: old encrypted data depends on the key resource, not the name of the retired service account.

## Identity inventory (owner-reported)

| Identity | Intended access |
| --- | --- |
| github-deployer | GitHub federation; image push, deploy existing services, act as approved runtime identities |
| janus-api | Firestore, scoped KMS use, impersonation of the Sheets reader |
| minerva-sheets-reader | Viewer access to explicitly shared workbook; no broad project data role |
| nyx-ui-runtime | Frontend runtime; no broad project data role |
| praxis-mcp-runtime | Access only to its required Secret Manager secrets |
| Default compute service account | Retained pending dependency and role audit |

The owner reported six remaining accounts with no user-managed keys in the service-account inventory after deleting five legacy identities. This does not independently establish effective IAM permissions, managed service-agent state or absence of dependencies. Review the default compute Editor grant and scheduled jobs before further changes.

The shared deployer is a pragmatic consolidation, not strong repository-to-repository isolation: each authorized repository can potentially exercise its combined permissions. Consider separate deployer identities if the trust boundary changes.

See [delivery](../deployments/ci-cd.md), [operations](../runbooks/operations.md). Source: deployment workflows in [Nyx](https://github.com/DonalGeraghty/nyx-ui/blob/main/.github/workflows/deploy-gcp.yml), [Janus](https://github.com/DonalGeraghty/janus-api/blob/main/.github/workflows/deploy.yml), [Praxis](https://github.com/DonalGeraghty/praxis-mcp/blob/main/.github/workflows/deploy.yml); live inventory is owner-reported.
