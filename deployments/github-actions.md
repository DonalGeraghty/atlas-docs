# GitHub Actions federation

Reviewed 2027-01-01 against the [application workflows](../infrastructure/cloud-deployment.md). GitHub Actions uses short-lived credentials for Google Cloud. Application deployers and the Olympus read-only planner have separate permissions.

1. The authorized job requests an OIDC token using `id-token: write`.
2. Google Cloud Workload Identity Federation checks the issuer, audience and mapped repository claims against the provider condition.
3. An approved principal can impersonate its designated service account. That account's IAM grants determine what it can do.

## Configuration

The owner-reported application provider restricts GitHub's issuer to the approved repository owner and `main`. Individual repository IDs are bound to the deployer. Confirm these settings in the live policies before changing access.

```text
assertion.repository_owner_id == '<OWNER_ID>' && assertion.ref == 'refs/heads/main'
principalSet://iam.googleapis.com/projects/<PROJECT_NUMBER>/locations/global/workloadIdentityPools/<POOL_ID>/attribute.repository_id/<REPOSITORY_ID>
```

The principal set requires an attribute mapping from `assertion.repository_id`. The bound identity needs `roles/iam.workloadIdentityUser` on the deployment service account. See [IAM](../infrastructure/service-accounts.md) for service and repository grants.

The app workflows read `GCP_WORKLOAD_IDENTITY_PROVIDER` and `GCP_SERVICE_ACCOUNT` from Actions variables. The running containers use their own runtime identities. The [Olympus planner](https://github.com/DonalGeraghty/olympus-infra/blob/main/docs/production-plan.md) has its own trust conditions for owner-triggered and scheduled read-only checks.

For failure checks, see [operations](../runbooks/operations.md#troubleshooting). For the image release flow, see [Cloud Run deployment](../infrastructure/cloud-deployment.md).
