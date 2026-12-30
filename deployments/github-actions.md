# GitHub Actions: build, authenticate and deploy

Reviewed 2026-12-30 against Janus and Praxis production workflows (Nyx description retained from the earlier review). This is the detailed delivery guide; [CI/CD overview](ci-cd.md) describes release policy and [cloud deployment](../infrastructure/cloud-deployment.md) lists runtime configuration.

## What GitHub Actions does

GitHub Actions runs repository-defined YAML workflows on temporary Ubuntu runners. Jobs contain ordered steps; separate jobs may have dependencies. CI checks code before release; CD publishes an application image and deploys a new Cloud Run revision. Atlas is documentation only and does not deploy an application.

```mermaid
flowchart TD
    A[Push / pull request / manual dispatch] --> B[Checkout repository]
    B --> C[Install locked or declared dependencies]
    C --> D[Run checks and tests]
    D --> E{Production job on main?}
    E -->|No| F[Finish CI without deployment]
    E -->|Yes| G[Build Docker image and authenticate using WIF]
    G --> H[Push commit-tagged image to Artifact Registry]
    H --> I[Deploy or update Cloud Run]
    I --> J[Check health or ready revision]
```

This is a conceptual sequence: Nyx authenticates before its deployment image build; Janus and Praxis build before authentication. The exact workflows below are authoritative.

## Workflow inventory

| Repository | Workflow files | Trigger and checks |
| --- | --- | --- |
| Nyx | deploy-gcp.yml | Push to main or codex branches, PR, manual dispatch. Separate check job runs npm ci, ESLint, Vitest, production bundle verification and legacy redirect container checks. Production job depends on checks and runs only on main outside PR events. |
| Janus | deploy.yml | Main push or manual dispatch from main; calls ci.yml as a required checks job, builds the Go image, federates, pushes, deploys and calls /health. |
| Janus | ci.yml | PR targeting main, selected migration/fix branch pushes and workflow_call. Go from go.mod, Java 21 for Firestore emulator, gofmt, go vet, CLI help, go test -race with emulator and Docker build. |
| Praxis | test.yml | PR and main pushes; Go from go.mod, go test -race, go vet, gofmt and Docker build. |
| Praxis | deploy.yml | Main push or manual dispatch from main; repeats race tests and vet, builds Go image before federation, updates existing service and reports ready revision. |

Nyx uses the production GitHub environment and cancels older in-progress runs in the same workflow/ref concurrency group. Praxis serializes deployments using a production concurrency group without cancelling the running deployment. Janus also serializes production deployments without cancelling an in-flight deployment, protecting initial JWT key provisioning. Required branch protection and environment approvals must be verified separately; workflow triggers alone do not establish that checks are mandatory.

## Authentication: GitHub to Google Cloud

No persistent service-account JSON key is needed. The GitHub workflow requests a short-lived OpenID Connect identity token and Google exchanges it through Workload Identity Federation (WIF). The deployment identity is separate from application runtime identities.

```mermaid
sequenceDiagram
    participant R as GitHub Actions runner
    participant O as GitHub OIDC issuer
    participant W as Google WIF / STS
    participant I as IAM Credentials
    participant A as Artifact Registry
    participant C as Cloud Run
    R->>O: Request job OIDC token
    O-->>R: Signed job identity claims
    R->>W: Exchange token via configured provider
    W->>W: Validate issuer, audience, mapping and condition
    W-->>R: Federated credentials
    R->>I: Impersonate authorized deployment account
    I-->>R: Short-lived Google access credentials
    R->>A: Authenticate Docker and push image
    R->>C: Deploy image using authorized IAM grants
    Note over C: Running container uses its own runtime identity
```

### Google Cloud trust setup

The owner-reported setup uses pool github-pool, provider github-provider and service account github-deployer. The provider trusts GitHub's OIDC issuer (https://token.actions.githubusercontent.com), maps repository identity claims, and restricts the repository owner ID and ref to main. Each approved repository ID has its own principal-set binding on the deployment account. Actual IDs are omitted and live policy has not been independently retrieved.

The relevant condition pattern is:

```text
assertion.repository_owner_id == '<OWNER_ID>' && assertion.ref == 'refs/heads/main'
```

The repository-specific member pattern is:

```text
principalSet://iam.googleapis.com/projects/<PROJECT_NUMBER>/locations/global/workloadIdentityPools/<POOL_ID>/attribute.repository_id/<REPOSITORY_ID>
```

This assumes attribute.repository_id is mapped from assertion.repository_id. Grant roles/iam.workloadIdentityUser on the deployer to each intended principal set. WIF authenticates the workload; IAM separately authorizes what it can do. A valid GitHub identity does not automatically grant registry, deployment or runtime impersonation access.

The deployer needs resource-scoped Artifact Registry Writer, Cloud Run deployment rights and Service Account User on the intended runtime identity as appropriate. See [IAM inventory](../infrastructure/service-accounts.md). The shared deployer creates a cross-repository trust boundary; separate deployer identities are a possible future improvement.

### GitHub configuration

Repository Settings → Secrets and variables → Actions → Variables:

| Variable | Example placeholder / meaning |
| --- | --- |
| GCP_WORKLOAD_IDENTITY_PROVIDER | projects/<PROJECT_NUMBER>/locations/global/workloadIdentityPools/<POOL_ID>/providers/<PROVIDER_ID> |
| GCP_SERVICE_ACCOUNT | github-deployer@<PROJECT_ID>.iam.gserviceaccount.com |
| CLOUD_RUN_SERVICE_ACCOUNT | Nyx only: nyx-ui-runtime@<PROJECT_ID>.iam.gserviceaccount.com |
| VITE_JANUS_API_URL | Nyx optional public build-time API origin |

Provider path and account email identify resources; they are not private keys. The obsolete GCP_SA_KEY is no longer referenced by any reviewed production workflow. Application secrets, such as Janus JWT and push settings, are separate from cloud authentication.

Illustrative deployment-job fragment, using the pattern from Nyx/Praxis (Janus currently uses v2 of the Google actions):

```yaml
permissions:
  contents: read
  id-token: write
steps:
  - uses: actions/checkout@v7
  - uses: google-github-actions/auth@v3
    with:
      workload_identity_provider: ${{ vars.GCP_WORKLOAD_IDENTITY_PROVIDER }}
      service_account: ${{ vars.GCP_SERVICE_ACCOUNT }}
  - uses: google-github-actions/setup-gcloud@v3
```

The id-token permission permits requesting GitHub OIDC tokens, not unrestricted Google access. Keep it on deployment jobs rather than ordinary test jobs. The auth action configures temporary credentials for subsequent SDK/CLI calls; do not copy credential files into images or artifacts. Nyx excludes gha-creds-*.json via .dockerignore. Janus and Praxis build before auth.

## Build and publish the image

Docker reads the repository Dockerfile and build context to produce an image containing the application's runtime and dependencies. A registry stores the image; Cloud Run starts containers from it. GitHub-hosted runners build the images, not Google Cloud Build. The original source-deployment pipeline uploaded source to Cloud Storage; that is historical, not required by these workflows.

```bash
IMAGE="$REGION-docker.pkg.dev/$PROJECT_ID/$REPOSITORY/$SERVICE"
docker build -t "$IMAGE:$GITHUB_SHA" .
gcloud auth configure-docker "$REGION-docker.pkg.dev" --quiet
docker push "$IMAGE:$GITHUB_SHA"
```

Illustrative commands only; actual step ordering and build flags vary. Nyx uses --pull, passes VITE_JANUS_API_URL as a build argument and pushes both the commit tag and latest. Janus and Praxis publish commit-tagged images. A commit tag aids traceability but is not an immutable digest; record the resolved image digest for precise recovery. No provider secret belongs in frontend build arguments.

## Deploy and verify

Nyx and Janus use gcloud run deploy with --image and explicit runtime service account. Praxis uses gcloud run services update with --image only, preserving existing runtime identity, environment, secret references and invocation policy.

```bash
# Illustrative image-based deployment; not a full replacement for repository workflow.
gcloud run deploy "$SERVICE" --image "$IMAGE:$GITHUB_SHA" \
  --project "$PROJECT_ID" --region "$REGION" \
  --service-account "$RUNTIME_SERVICE_ACCOUNT"
# Praxis's existing-service image update pattern:
gcloud run services update "$SERVICE" --image "$IMAGE:$GITHUB_SHA" \
  --project "$PROJECT_ID" --region "$REGION"
```

Nyx uses /health startup and liveness probes, then retries a smoke request. Janus calls /health after deployment. Praxis reports latest ready revision and URL; that is not proof of OAuth or upstream nutrition success. Use [release verification](../runbooks/operations.md) for feature-level checks. Roll back to a known-good revision only after checking schema and auth compatibility. Cloud Run uses the runtime account, not the GitHub deployer, after deployment.

## Troubleshooting

| Failure | Check |
| --- | --- |
| No deployment job | Trigger, branch ref, PR guard, check-job status |
| OIDC token unavailable | id-token: write on deployment job |
| Federation rejected | Provider resource name, issuer/audience, attribute mapping, owner/ref condition and repository ID binding |
| Impersonation denied | Workload Identity User grant on deployer |
| Docker push denied | Registry location, credential helper and repository-scoped writer role |
| Cloud Run deployment denied | Service-level role and actAs on intended runtime account |
| Image starts but app fails | Runtime configuration, secret access, container port, health and logs |
| Praxis ready but tools fail | OAuth and Janus upstream token; see [MCP guide](../integrations/mcp.md) |

Never reinstate a long-lived JSON key or relax federation conditions to bypass a failed deployment. Use sanitized logs and record the failing stage.

## Sources

- [Nyx deploy workflow](https://github.com/DonalGeraghty/nyx-ui/blob/main/.github/workflows/deploy-gcp.yml)
- [Janus deploy workflow](https://github.com/DonalGeraghty/janus-api/blob/main/.github/workflows/deploy.yml)
- [Janus PR checks](https://github.com/DonalGeraghty/janus-api/blob/a8a3cfa901239699afa9914563db7660120fef69/.github/workflows/ci.yml)
- [Praxis deploy workflow](https://github.com/DonalGeraghty/praxis-mcp/blob/main/.github/workflows/deploy.yml)
- [Praxis tests](https://github.com/DonalGeraghty/praxis-mcp/blob/main/.github/workflows/test.yml)
- [Nyx keyless migration](https://github.com/DonalGeraghty/nyx-ui/pull/29), [Janus migration](https://github.com/DonalGeraghty/janus-api/pull/50), [Praxis deployment](https://github.com/DonalGeraghty/praxis-mcp/pull/2)

Live federation policies, branch protection, secret existence and deployment outcomes require separate verification.
