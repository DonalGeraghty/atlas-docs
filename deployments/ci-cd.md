# CI/CD and deployment

Janus and Praxis reviewed 2026-12-30 from workflow source; Nyx retained from earlier review. All three production deployment jobs are restricted to main and use Workload Identity Federation, not persistent JSON service-account keys.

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
| Janus | ci.yml, deploy.yml | gofmt, go vet, CLI check, go test -race with Firestore emulator, container build; deploy gates on checks then /health |
| Praxis | test.yml, deploy.yml | go test -race, go vet, formatting (test.yml), container build, ready revision check |

Janus ci.yml runs on PRs targeting main, selected branch pushes and as a reusable workflow required by deploy.yml on main. Praxis deploy.yml runs race tests and vet before building and authenticating. Inspect actual job results and branch protection rather than assuming checks are mandatory. Nyx workflow details reflect the earlier review.

For the exact workflow stages, GitHub OIDC token exchange, IAM trust setup, Docker build/push commands and failure diagnostics, see [GitHub Actions delivery guide](github-actions.md).

## Configuration

Required Actions variables for all: GCP_WORKLOAD_IDENTITY_PROVIDER, GCP_SERVICE_ACCOUNT. Nyx also requires CLOUD_RUN_SERVICE_ACCOUNT and optionally accepts VITE_JANUS_API_URL. Nyx explicitly fails on missing required variables and no longer falls back to GCP_SA_KEY. Janus's workflow passes application secret configuration separately; see [authentication](../security/authentication.md).

Praxis updates the existing image only and preserves invocation policy, identity and configuration. Janus deploys with an explicit runtime identity and sets its environment variables; infrastructure provisioning is separate. Nyx deploys with its dedicated runtime identity and health probes.

## Reviewed release evidence

| Backend commit | GitHub Actions evidence |
| --- | --- |
| [Janus a8a3cfa](https://github.com/DonalGeraghty/janus-api/blob/a8a3cfa901239699afa9914563db7660120fef69/README.md) | [26 Dec 2026 release](https://github.com/DonalGeraghty/janus-api/actions/runs/52006142788): checks (including emulator/race tests), deploy and /health steps successful |
| [Praxis a48007c](https://github.com/DonalGeraghty/praxis-mcp/blob/a48007ca73dcda3ced54705ba12a68bdae5ab7ed/README.md) | [29 Dec 2026 tests](https://github.com/DonalGeraghty/praxis-mcp/actions/runs/52634662629) and [release](https://github.com/DonalGeraghty/praxis-mcp/actions/runs/52634662656): race/vet/build, image update and ready revision reporting successful |

Verified job conclusions on 2026-12-30. These runs are delivery evidence, not a live Cloud Run traffic/IAM audit or end-to-end OAuth/nutrition smoke test; those checks remain open. No new deployment was triggered by this documentation review.

## Releases

Review PRs; merge to main; inspect Actions results, revision readiness, and feature-level smoke tests. For rollback, select the last known-good Cloud Run revision and verify traffic, compatibility and auth. Rollback of a habit storage schema change needs care: an old revision may write the retired collection. Never roll back public Praxis to bearer mode without revoking public invocation first.

Sources: [Nyx workflow](https://github.com/DonalGeraghty/nyx-ui/blob/main/.github/workflows/deploy-gcp.yml), [Janus workflow](https://github.com/DonalGeraghty/janus-api/blob/main/.github/workflows/deploy.yml), [Praxis workflow](https://github.com/DonalGeraghty/praxis-mcp/blob/main/.github/workflows/deploy.yml), [Nyx keyless PR](https://github.com/DonalGeraghty/nyx-ui/pull/29).
