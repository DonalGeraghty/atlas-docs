# Roadmap

Checked items record completed work at the scope stated. Open items track proposals and remaining verification.

## Verify the current platform

- Janus and Praxis reviewed main-branch deployment workflows succeeded; verify Nyx's current release, live traffic/IAM and post-migration feature-level regressions. See [release evidence](deployments/ci-cd.md#reviewed-release-evidence).
- Check reminder delivery beyond the [regional Scheduler query](infrastructure/olympus.md#verification-on-2026-12-31). Audit default compute identity dependencies before reducing access.
- Review Firestore deletion safeguards, point-in-time recovery and independent restore options before database adoption.
- Verify that all three MCP tools work through the current ChatGPT connection.
- Reconcile remaining Nyx README drift against its current main-branch behavior.
- Confirm refresh-token issuance/renewal for Praxis Connect V2 and scheduled client runs; no live Auth0 settings were audited.
- Confirm new habit state persists in habits/state and old check-ins are intentionally retained or cleared.

## Potential engineering improvements

- Split shared GitHub deployer into per-repository identities if stricter separation is useful.
- Consider migrating Janus deployment-time application secrets to runtime Secret Manager references.
- Consider durable finance snapshots only if instance-local refresh becomes a real operational problem.
- Expand Praxis to other domains only after defining separate scopes, explicit data contracts, authorization tests and a clear user need.
- Keep Atlas synchronized through focused updates when cross-project behavior changes; do not duplicate every code detail.

## Planned portfolio and platform engineering work

Terraform adoption has started in [Olympus](infrastructure/olympus.md). Kubernetes remains a proposed experiment.

### Phase 1 — Terraform

- [x] Establish Olympus as the dedicated infrastructure repository and keep Atlas as the cross-project reference.
- [x] Add state bucket configuration, opt-in registry and service account resources, a read-only inventory script and validation CI without cloud credentials.
- [x] Add opt-in API and individual IAM member configuration. Cross-check the initial service, registry and identity candidates against live metadata.
- [x] Create and verify the protected state bucket in the separate bootstrap root.
- [x] Initialize the production GCS backend and import the three Artifact Registry repositories with a verified no-change plan.
- [x] Import five user-managed service accounts and verify the [eight-resource baseline](infrastructure/olympus.md#verification-on-2026-12-31).
- [x] Import the 12 confirmed API enablement records and verify the [20-resource baseline](infrastructure/olympus.md#verification-on-2026-12-31). Leave the disabled candidate outside Terraform.
- [x] Import 14 approved [direct IAM grants](infrastructure/olympus.md#direct-iam-grants) and verify the 34-resource production baseline.
- [x] Store [cloud recovery copies](infrastructure/olympus.md#cloud-recovery) outside the production state bucket and verify the baseline from a fresh checkout.
- [ ] Complete the effective access audit and test lock contention and full restore.
- [ ] Complete the inventory and assess module coverage for Cloud Run, Firestore and indexes, federation, Secret Manager metadata, Cloud KMS and monitoring.
- [ ] Import existing resources incrementally; require reviewed plans with no unintended changes before applying. Protect Firestore and other critical resources from accidental deletion.
- [x] Configure the dedicated [read-only planner](infrastructure/olympus.md#manual-production-plan) and verify the local production check.
- [x] Verify a [manual production plan from GitHub Actions](infrastructure/olympus.md#manual-production-plan) on main, including federation and the full expected resource set.
- [x] Verify the [Terraform security scan](infrastructure/olympus.md#scheduled-drift-checks-and-security-scanning) on a pull request.
- [x] Confirm the first scheduled production plan on main, including authentication and the complete resource count at the time.
- [ ] Assess branch protections and required checks. Design separate approval and deployment permissions before adding any apply workflow.
- [x] Adopt [Praxis runtime settings](infrastructure/olympus.md#praxis-cloud-run-adoption) while keeping image releases in the application repo.
- [x] Verify the Nyx image-only release and isolated runtime import.
- [x] Adopt [Nyx runtime settings in production](infrastructure/olympus.md#nyx-cloud-run-adoption) and verify the 36-resource baseline.
- [x] Verify the Janus signing-key reference and image-only release.
- [x] Adopt [Janus runtime settings](infrastructure/olympus.md#janus-cloud-run-adoption) and verify the 37-resource baseline.
- [ ] Add infrastructure regression tests and document drift detection, rollback, recovery and costs.

### Phase 2 — Kubernetes

- [ ] Retain Cloud Run as production; evaluate GKE, local kind or K3s on Raspberry Pi for isolated staging and experimentation.
- [ ] Reuse compatible container images; isolate test data and credentials.
- [ ] Introduce deployments, services, health probes, resource limits, autoscaling and network policies; evaluate Helm for reusable packaging.
- [ ] Automate SDET scenarios for self-healing, failed deployments, rolling updates, rollback, scaling and access boundaries.
- [ ] If GKE is selected, provision it with Terraform and review cost controls first.

Hosting choice, repository creation and production migration are not approved implementation decisions. No production changes are required to begin the learning work.

See [decisions](decisions/README.md) for accepted design choices and [operations](runbooks/operations.md) for verification.
