# Google Cloud infrastructure

Reviewed 2027-01-01 against the [release workflows](cloud-deployment.md) and [Olympus coverage](olympus.md). Nyx, Janus and Praxis are separate Cloud Run services in europe-west1. Each application has a runtime identity.

| Service | Purpose |
| --- | --- |
| Cloud Run and Artifact Registry | Run the three containers and store their release images |
| Cloud Storage | Hold Terraform state and separate recovery copies |
| Firestore | Store Janus account data, nutrition, habits and settings |
| Cloud KMS | Protect Janus provider credentials |
| Secret Manager | Supply runtime credentials, including the Janus signing key and Praxis upstream token |
| IAM and Workload Identity Federation | Authorize cloud access and exchange GitHub identity for short-lived credentials |
| Cloud Logging and Monitoring | Inspect revisions, errors and resource usage |
| Cloud Scheduler | Planned or separately provisioned reminder trigger. The last regional inventory found no jobs |

[Cloud Run releases](cloud-deployment.md) explains how images reach the services. [Olympus](olympus.md) records Terraform coverage, [IAM](service-accounts.md) covers identities, and [cloud operations](cloud-operations.md) covers costs and recovery checks.

Janus reads the authoritative finance workbook through [Google Sheets](../integrations/finance.md). The MCP client authenticates through [Auth0](../integrations/mcp.md). These are separate integrations.
