# Service accounts and IAM

Reviewed 2026-12-11. Six accounts remained in the owner's console inventory, with no user-managed keys shown. The following is the intended and previously reported access design, not an independently retrieved effective IAM policy.

On 2026-12-31, the [Olympus IAM adoption check](../events/2026-12.md#2026-12-31--olympus-bootstrap) verified selected direct grants against live policies. The table also includes earlier reports and intended restrictions that still need separate verification.

| Account | Used by | Roles / scope to verify |
| --- | --- | --- |
| github-deployer | GitHub Actions for Nyx, Janus, Praxis | Workload Identity User binding on deployer for approved repository principals; Artifact Registry Writer on each image repository; Cloud Run Admin on Nyx/Janus and Developer on Praxis service; Service Account User on approved runtime identities |
| janus-api | Janus Cloud Run | Datastore User for Firestore; previously reported Viewer grant (review necessity); CryptoKey Encrypter/Decrypter on existing KMS key; Token Creator on Sheets reader; scoped Secret Accessor for the signing key |
| minerva-sheets-reader | Janus impersonation | No broad project role required; Viewer sharing on approved workbook; caller obtains spreadsheets.readonly scoped access token |
| nyx-ui-runtime | Nyx Cloud Run | No project-wide data role required for static frontend |
| praxis-mcp-runtime | Praxis Cloud Run | Secret Manager Secret Accessor on required individual secrets only; no Firestore or KMS access needed |
| Default compute service account | Default Google Cloud identity | Previously reported Editor grant; verify actual dependencies and role before reducing access |
| Olympus planner | Production Terraform checks | Dedicated read-only access to the tracked resources and state snapshot. See [production plans](olympus.md#production-plans) |

Role identifiers for audit: roles/iam.workloadIdentityUser, roles/artifactregistry.writer, roles/run.admin, roles/run.developer, roles/iam.serviceAccountUser, roles/datastore.user, roles/cloudkms.cryptoKeyEncrypterDecrypter, roles/iam.serviceAccountTokenCreator, roles/secretmanager.secretAccessor. Workbook Viewer is document sharing, not project IAM Viewer.

## Distinct identities

Deployment identity can deliver software; runtime identity is what the running container uses. The deployment account is not attached to any application. Runtime applications use Application Default Credentials through their attached identity rather than downloading a JSON key. Google-managed service agents are distinct and must not be deleted merely because they appear unfamiliar.

The shared deployer is authorized for three repositories; its combined permissions are accessible to any trusted deployment repository. Per-repository deployers would improve isolation if requirements grow. A repository's ability to deploy a runtime image is itself a privileged capability.

## Federation

The owner configured a GitHub OIDC provider restricted to the approved repository owner and main branch, with repository-ID-specific bindings. Verify the provider's issuer, attribute mappings, condition and principal-set bindings against the actual repositories. Never broaden trust to arbitrary repositories or branches to resolve a failing release.

## Retirement history

Five legacy accounts were reported deleted: aether-github-deployer, firebase-service-account, github-actions, janus-gate and master-service-account. The visible inventory went from 11 accounts and six user-managed keys to six accounts and zero shown keys. This is not a full IAM audit; verify residual bindings and dependent workloads. Do not confuse retired janus-gate identity with the retained KMS keyring of the same name.

## Safe inspection

```bash
gcloud iam service-accounts list --project="$PROJECT_ID"
gcloud projects get-iam-policy "$PROJECT_ID"
gcloud iam service-accounts get-iam-policy "$SERVICE_ACCOUNT"
gcloud run services get-iam-policy "$SERVICE" --project="$PROJECT_ID" --region="$REGION"
gcloud artifacts repositories get-iam-policy "$REPOSITORY" --project="$PROJECT_ID" --location="$REGION"
```

Project policy alone is insufficient: inspect resource policies, service-account policies, inherited grants, key policies and workbook sharing. Do not publish raw policy output. For further retirement, check dependencies, disable first where possible, monitor and verify before deletion.

Provisioning source link updated 2026-12-30; the reported IAM inventory above has not been re-audited.

Sources: [Janus Sheets provisioning](https://github.com/DonalGeraghty/janus-api/blob/a8a3cfa901239699afa9914563db7660120fef69/internal/app/admin.go), [deployment guide](cloud-deployment.md), owner-reported IAM setup and inventory. [Cloud overview](google-cloud.md).
