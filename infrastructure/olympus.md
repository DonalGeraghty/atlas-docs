# Olympus and Terraform adoption

Reviewed 2026-12-31 against [Olympus 150d55b](https://github.com/DonalGeraghty/olympus-infra/tree/150d55b4a2ee2fc589f5a92bf689ef490feabc9b).

Olympus owns the Terraform configuration and infrastructure tests for Nyx, Janus and Praxis. **No production imports or remote state setup have been verified in Atlas.** The production configuration selects no resources by default.

## What the repository covers

| Area | Implemented in source | Evidence still needed |
| --- | --- | --- |
| [State storage](https://github.com/DonalGeraghty/olympus-infra/tree/main/bootstrap) | A separate Terraform root defines a versioned GCS bucket with uniform access, public access prevention and deletion safeguards. | Confirm bucket ownership, access, recovery arrangements and production backend initialization. |
| [Production](https://github.com/DonalGeraghty/olympus-infra/tree/main/environments/production) | The GCS-backed root passes explicitly selected standard Docker repositories and user-managed service accounts to the [foundation module](https://github.com/DonalGeraghty/olympus-infra/tree/main/modules/foundation). | Verify existing settings, approved imports and a reviewed plan showing no changes or drift for each batch. |
| [Validation](https://github.com/DonalGeraghty/olympus-infra/blob/main/.github/workflows/validate.yml) | CI checks formatting, validates configurations with backends disabled, runs mocked tests, checks inventory script syntax and tests the Python plan checker. | Live plans and applies are outside this workflow. |

## Ownership during adoption

The [application workflows](cloud-deployment.md) retain Cloud Run delivery. Nyx and Janus also set runtime configuration during deployment. Agree on ownership of individual fields and move sensitive values to secret references before transferring runtime settings to Terraform. IAM grants, federation, Firestore, KMS, secret management and Scheduler remain outside the initial module.

Use the [Olympus adoption guide](https://github.com/DonalGeraghty/olympus-infra/blob/main/docs/adoption.md) for inventory, approval, bootstrap and import steps. Each state or cloud change requires explicit owner approval. A clean plan covers only configured resources. It cannot establish that the inventory is complete.

When ownership changes, update this page and the [roadmap](../roadmap.md) with the resource category, review date and sanitized evidence. Record significant transitions in the event history. Keep state, plans, credentials and live inventory private.
