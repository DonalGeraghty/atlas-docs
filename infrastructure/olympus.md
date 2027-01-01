# Olympus and Terraform adoption

Reviewed 2026-12-31 against [Olympus 61c666f](https://github.com/DonalGeraghty/olympus-infra/tree/61c666f7ab5bfc3ad927cf20c90d8405bfa614e5) and selected live Google Cloud metadata.

Olympus owns the Terraform configuration and infrastructure tests for Nyx, Janus and Praxis. **The production GCS backend tracks 37 resources** across three Artifact Registry repositories, five user-managed service accounts, 12 API enablement records, 14 individual IAM grants and all three Cloud Run services. The committed defaults select no resources. Use the complete private configuration for the existing state.

## What the repository covers

| Area | Implemented in source | Evidence still needed |
| --- | --- | --- |
| [State storage](https://github.com/DonalGeraghty/olympus-infra/tree/main/bootstrap) | A separate Terraform root defines a versioned GCS bucket with uniform access, public access prevention and deletion safeguards. | Review effective access, independent recovery and lock contention. |
| [Access](https://github.com/DonalGeraghty/olympus-infra/tree/main/modules/access) | Opt-in API enablement and individual IAM members for selected resources. | Verify each enabled API and direct unconditional grant before import. Exclude inherited roles and secret payloads. |
| [Production](https://github.com/DonalGeraghty/olympus-infra/tree/main/environments/production) | The GCS-backed root passes explicitly selected standard Docker repositories and user-managed service accounts to the [foundation module](https://github.com/DonalGeraghty/olympus-infra/tree/main/modules/foundation). | Repeat the no-change check after each import and verify the full expected resource set. |
| [Validation](https://github.com/DonalGeraghty/olympus-infra/blob/main/.github/workflows/validate.yml) | CI checks formatting, validates configurations with backends disabled, runs mocked tests, checks inventory script syntax and tests the Python plan checker. | Live plans and applies are outside this workflow. |

## Verification on 2026-12-31

The [candidate inventory](https://github.com/DonalGeraghty/olympus-infra/blob/main/docs/atlas-adoption.md) guided a read-only check. All three expected Cloud Run services, their three standard Docker repositories and five named service accounts matched. The regional Scheduler query returned no jobs. Billing access was denied. These checks do not establish service health, coverage of other regions or effective IAM.

The approved bootstrap plan created one EU bucket. Storage metadata confirmed versioning, uniform access and enforced public access prevention. A separately approved change removed the default Editor and Viewer grants from the bucket policy. A read-back confirmed only Owner grants remained on that policy. Project IAM was unchanged. Review inherited access separately. A fresh bootstrap plan returned no changes.

Bootstrap still uses local state. A [verified cloud recovery copy](#cloud-recovery) is held separately from the production state bucket.

The approved imports added the Nyx, Janus and Praxis Docker repositories one at a time. The first plan proposed adding a Docker settings block. The [tested module revision](https://github.com/DonalGeraghty/olympus-infra/commit/f186127247ba460d8442d70bc7850a98c5fd5466) preserves an absent block. Each import then passed its baseline. A repeat production plan confirmed all three addresses, zero managed changes and no recorded drift. No registry changes were applied. Use this revision or a successor that includes the fix when checking the production baseline.

After an encrypted state backup, the [merged foundation module](https://github.com/DonalGeraghty/olympus-infra/blob/61c666f7ab5bfc3ad927cf20c90d8405bfa614e5/modules/foundation/main.tf) tracked the five named user-managed [service accounts](service-accounts.md). Each import passed a separate baseline. A repeat plan confirmed all eight resources with zero changes or recorded drift. The default compute identity, IAM grants and account keys were outside this batch.

Service Usage reported 12 of the 13 [candidate APIs](https://github.com/DonalGeraghty/olympus-infra/blob/61c666f7ab5bfc3ad927cf20c90d8405bfa614e5/inventory/atlas.json) enabled. After an encrypted state backup, the [access module](https://github.com/DonalGeraghty/olympus-infra/blob/61c666f7ab5bfc3ad927cf20c90d8405bfa614e5/modules/access/main.tf) adopted those 12 enablement records individually. The remaining candidate stayed outside Terraform. Each import passed a baseline check. A repeat plan confirmed all 20 expected resources with no changes or recorded drift, and a separate Service Usage query confirmed all 12 APIs remained enabled.

API adoption covers whether a service is enabled in the project. It does not transfer ownership of the underlying databases, workloads, secrets or IAM grants. No apply ran during this batch.

### Direct IAM grants

After an encrypted state backup, the [access module](https://github.com/DonalGeraghty/olympus-infra/blob/61c666f7ab5bfc3ad927cf20c90d8405bfa614e5/modules/access/main.tf) adopted 14 direct, unconditional grants. Three apply to Artifact Registry repositories, three to Cloud Run services, four to service accounts, one to the project, one to a KMS key and two to individual secrets.

Each import passed a separate plan check. The repeat plan verified all 34 expected resources with no changes or recorded drift. A separate read of the live policies confirmed all 14 target, role and member combinations. No IAM policies changed and no secret payloads were accessed. Federation, inherited permissions and conditional grants were outside this batch. The checks do not establish [effective access](service-accounts.md).

## Manual production plan

On 2026-12-31, the owner approved a dedicated read-only planner. The federation provider and service account binding were checked against the Olympus repository, owner, manual dispatch, workflow and main branch restrictions. The GitHub environment accepted only the main branch and contained the expected encrypted inputs. The planner can read selected resource and IAM metadata, list the state bucket and read the production state object. It has no deployment role. The planner infrastructure remains outside the 34-resource baseline.

The [production workflow](https://github.com/DonalGeraghty/olympus-infra/blob/0e2b286bb419193b0b41e5c22593e9bacde0caf4/.github/workflows/production-plan.yml) runs separately from PR validation. A local test initially detected a changed project policy fingerprint after the planner grant. A separately approved refresh-only operation updated that metadata in state. The subsequent local plan verified all 34 resources with no changes or drift using local credentials.

On 2026-12-31, the [first manual GitHub Actions run](https://github.com/DonalGeraghty/olympus-infra/actions/runs/53002109965) on main at `0e2b286` authenticated through federation and verified all 34 expected resources with no changes or drift. No apply ran.

Follow the [operator guide](https://github.com/DonalGeraghty/olympus-infra/blob/main/docs/production-plan.md) to repeat the check. Avoid concurrent state maintenance because this identity cannot write a lock. A successful check does not authorize an apply.

## Scheduled drift checks and security scanning

On 2026-12-31, the planner's federation condition was extended to accept scheduled runs as well as manual dispatch. The existing owner, repository, branch, environment and workflow restrictions remain in force. No new resource permissions were granted. A [manual run after the change](https://github.com/DonalGeraghty/olympus-infra/actions/runs/53003039350) verified all 34 resources without drift.

[Olympus PR 4](https://github.com/DonalGeraghty/olympus-infra/pull/4) requests the read-only check at 07:17 UTC daily on main. GitHub ran the [first scheduled check](https://github.com/DonalGeraghty/olympus-infra/actions/runs/53161562558) on 2027-01-01 at 15:51 UTC. It verified the then-current 35-resource baseline. A successful manual run provides separate evidence for the newer baseline. See the [operator guide](https://github.com/DonalGeraghty/olympus-infra/blob/main/docs/production-plan.md) for scheduling and failure handling.

The [Terraform security job](https://github.com/DonalGeraghty/olympus-infra/actions/runs/53003205713/job/164114320725) passed on the PR. It uses synthetic inputs and fails on high or critical Trivy findings without cloud credentials. Local testing caught an excessive project role through the access module but missed a standalone public bucket grant when the target bucket definition was absent. Continue checking live IAM policies separately.

## Cloud recovery

On 2027-01-01, a separate versioned EU bucket was created for the production inputs, backend settings, bootstrap inputs and bootstrap state. Live metadata confirmed uniform access and enforced public access prevention. The bucket policy contains only project-owner grants. This check covered the direct bucket policy. The recovery bucket shares the production Google Cloud project, so this procedure covers laptop loss and loss of the production state bucket while the project remains accessible.

From a clean checkout, sign in with an authorized project owner identity and identify the Olympus recovery bucket in Cloud Storage. Download the latest copies under `olympus/` to a private directory outside the checkout. Use the downloaded backend and production variables with the [Olympus adoption guide](https://github.com/DonalGeraghty/olympus-infra/blob/main/docs/adoption.md). Keep the bootstrap state for an approved bootstrap recovery operation. Refresh the recovery copies after approved changes to the saved inputs or bootstrap state.

The four downloaded objects matched their local originals by SHA-256. A fresh checkout used the cloud copy of the input configuration and the existing production state to verify all 34 resources with no changes or drift. A full rebuild and application data restore remain untested.

## Praxis Cloud Run adoption

On 2027-01-01, the [Praxis definition](https://github.com/DonalGeraghty/olympus-infra/blob/05cb53b59ac1231f2df3c86ea72d3f1382938d8e/environments/production/praxis.tf) was imported into production state after a verified encrypted backup. Terraform tracks runtime identity, scaling, container settings, startup probe and Secret Manager references. The Praxis release workflow controls the running image. Terraform preserves release and build metadata on the existing service.

The local plan and the [manual GitHub run](https://github.com/DonalGeraghty/olympus-infra/actions/runs/53155884699) verified all 35 resources with no changes or drift. The planner gained read access to Cloud Run service metadata. Its encrypted inputs and the private recovery copy were refreshed. No apply ran and no service or secret payload changed.

## Nyx Cloud Run adoption

Nyx's [first image-only release](https://github.com/DonalGeraghty/nyx-ui/actions/runs/53180352241) passed the health check and preserved the runtime settings checked before and after the release. The [Nyx Terraform definition](https://github.com/DonalGeraghty/olympus-infra/blob/fc321ffe2da71a6966bbb748200b9ee8a0d95c1d/environments/production/nyx.tf) tracks settings including runtime identity, scaling and both HTTP probes. The release workflow still controls the image.

On 2027-01-01, an approved refresh-only plan recorded an Artifact Registry timestamp in state after an encrypted backup. The approved Nyx import followed. Local and [GitHub plans](https://github.com/DonalGeraghty/olympus-infra/actions/runs/53183130576) verified 36 resources with zero changes or drift. The encrypted planner input and private recovery copy were refreshed. No live resource settings or IAM grants changed.

## Janus Cloud Run adoption

After the signing key moved to a pinned Secret Manager reference and the image-only release passed, the [Janus definition](https://github.com/DonalGeraghty/olympus-infra/blob/d3672d3969a5965518009f818be258bd2f09c390/environments/production/janus.tf) passed an isolated import plan. The owner confirmed the two optional credential entries were empty.

The production import followed an encrypted state backup and an approved refresh-only update to an Artifact Registry timestamp. Local and [GitHub plans](https://github.com/DonalGeraghty/olympus-infra/actions/runs/53188795976) verified all 37 resources with no changes or drift. The encrypted planner inputs and private recovery copy were refreshed. No live service settings, permissions or secret payloads changed.

## Where to change runtime settings

Since 2027-01-01, Olympus's [per-service Terraform files](https://github.com/DonalGeraghty/olympus-infra/tree/bb984162ad3ceb417083e2c39b0230ad05a5c66c/environments/production) hold CPU, memory, ports, scaling, request limits and probes for all three apps. They also hold the Janus model defaults and the Praxis authorization mode. Private production inputs still select the services and provide production identifiers, image references and private settings or secret references.

The local, GitHub and recovery inputs were updated to remove the duplicated settings. The previous recovery object version remains available. The [GitHub plan using the smaller input](https://github.com/DonalGeraghty/olympus-infra/actions/runs/53191406135) verified all 37 resources with no changes or drift.

## Ownership during adoption

The [application workflows](cloud-deployment.md) retain Cloud Run image delivery. Olympus tracks the runtime settings for Nyx, Janus and Praxis.

Federation configuration, Firestore, KMS keys, secret objects and Scheduler remain outside the current modules.

Use the [Olympus adoption guide](https://github.com/DonalGeraghty/olympus-infra/blob/main/docs/adoption.md) for inventory, approval, bootstrap and import steps. Each state or cloud change requires explicit owner approval. A clean plan covers only configured resources. It cannot establish that the inventory is complete.

When ownership changes, update this page and the [roadmap](../roadmap.md) with the resource category, review date and sanitized evidence. Record significant transitions in the event history. Keep state, plans, credentials and live inventory private.
