# CI/CD and deployment

Reviewed 2026-12-11 from workflow source. All three production deployment jobs are restricted to main and use Workload Identity Federation, not persistent JSON service-account keys.

```mermaid
flowchart LR
    P[Pull request] --> C[Relevant CI checks]
    C --> M[Merge to main]
    M --> D[Production workflow]
    D --> B[Build and test]
    D --> W[GitHub OIDC / WIF]
    W --> R[Artifact Registry]
    B --> R
    R --> S[Cloud Run revision]
    S --> V[Health / readiness]
```

Actual step ordering differs: Janus and Praxis build before cloud authentication; Nyx authenticates before its deployment image build and excludes generated credential files in .dockerignore.

| Repository | Workflow | Verification |
| --- | --- | --- |
| Nyx | deploy-gcp.yml | ESLint, Vitest, production bundle, legacy redirect tests, /health |
| Janus | deploy.yml | Python import checks and unittest suite in deployment job, /health; separate finance-checks workflow |
| Praxis | deploy.yml, test.yml | Python unittest, image build, ready revision check |

Janus deploy.yml skips its deployment job on PRs; finance-checks.yml separately runs the full unittest discovery suite for PRs targeting main. Inspect actual job results and branch protection rather than assuming checks are mandatory.

For the exact workflow stages, GitHub OIDC token exchange, IAM trust setup, Docker build/push commands and failure diagnostics, see [GitHub Actions delivery guide](github-actions.md).

## Configuration

Required Actions variables for all: GCP_WORKLOAD_IDENTITY_PROVIDER, GCP_SERVICE_ACCOUNT. Nyx also requires CLOUD_RUN_SERVICE_ACCOUNT and optionally accepts VITE_JANUS_API_URL. Nyx explicitly fails on missing required variables and no longer falls back to GCP_SA_KEY. Janus's workflow passes application secret configuration separately; see [authentication](../security/authentication.md).

Praxis updates the existing image only and preserves invocation policy, identity and configuration. Janus deploys with an explicit runtime identity and sets its environment variables; infrastructure provisioning is separate. Nyx deploys with its dedicated runtime identity and health probes.

## Releases

Review PRs; merge to main; inspect Actions results, revision readiness, and feature-level smoke tests. For rollback, select the last known-good Cloud Run revision and verify traffic, compatibility and auth. Rollback of a habit storage schema change needs care: an old revision may write the retired collection. Never roll back public Praxis to bearer mode without revoking public invocation first.

Sources: [Nyx workflow](https://github.com/DonalGeraghty/nyx-ui/blob/main/.github/workflows/deploy-gcp.yml), [Janus workflow](https://github.com/DonalGeraghty/janus-api/blob/main/.github/workflows/deploy.yml), [Praxis workflow](https://github.com/DonalGeraghty/praxis-mcp/blob/main/.github/workflows/deploy.yml), [Nyx keyless PR](https://github.com/DonalGeraghty/nyx-ui/pull/29).
