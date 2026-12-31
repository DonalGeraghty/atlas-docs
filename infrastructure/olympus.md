# Olympus and Terraform adoption

Reviewed 2026-12-31 against [Olympus 2c23047](https://github.com/DonalGeraghty/olympus-infra/tree/2c2304798d6b0249195ebbb19d43c5f7621f6388) and selected live Google Cloud metadata.

Olympus owns the Terraform configuration and infrastructure tests for Nyx, Janus and Praxis. **The production GCS backend tracks three Artifact Registry repositories.** The committed defaults select no resources. Use the complete private configuration for the existing state.

## What the repository covers

| Area | Implemented in source | Evidence still needed |
| --- | --- | --- |
| [State storage](https://github.com/DonalGeraghty/olympus-infra/tree/main/bootstrap) | A separate Terraform root defines a versioned GCS bucket with uniform access, public access prevention and deletion safeguards. | Review effective access, independent recovery and lock contention. |
| [Access](https://github.com/DonalGeraghty/olympus-infra/tree/main/modules/access) | Opt-in API enablement and individual IAM members for selected resources. | Verify each enabled API and direct unconditional grant before import. Exclude inherited roles and secret payloads. |
| [Production](https://github.com/DonalGeraghty/olympus-infra/tree/main/environments/production) | The GCS-backed root passes explicitly selected standard Docker repositories and user-managed service accounts to the [foundation module](https://github.com/DonalGeraghty/olympus-infra/tree/main/modules/foundation). | Verify settings and obtain approval before importing service accounts. Repeat the no-change check after each import. |
| [Validation](https://github.com/DonalGeraghty/olympus-infra/blob/main/.github/workflows/validate.yml) | CI checks formatting, validates configurations with backends disabled, runs mocked tests, checks inventory script syntax and tests the Python plan checker. | Live plans and applies are outside this workflow. |

## Verification on 2026-12-31

The [candidate inventory](https://github.com/DonalGeraghty/olympus-infra/blob/main/docs/atlas-adoption.md) guided a read-only check. All three expected Cloud Run services, their three standard Docker repositories and five named service accounts matched. The regional Scheduler query returned no jobs. Billing access was denied. These checks do not establish service health, coverage of other regions or effective IAM.

The approved bootstrap plan created one EU bucket. Storage metadata confirmed versioning, uniform access and enforced public access prevention. A separately approved change removed the default Editor and Viewer grants from the bucket policy. A read-back confirmed only Owner grants remained on that policy. Project IAM was unchanged. Review inherited access separately. A fresh bootstrap plan returned no changes.

Bootstrap state remains local with a user-encrypted backup on the same machine. Establish independent recovery before relying on it for disaster recovery.

The approved imports added the Nyx, Janus and Praxis Docker repositories one at a time. The first plan proposed adding a Docker settings block. The [tested module revision](https://github.com/DonalGeraghty/olympus-infra/commit/f186127247ba460d8442d70bc7850a98c5fd5466) preserves an absent block. Each import then passed its baseline. A repeat production plan confirmed all three addresses, zero managed changes and no recorded drift. No registry changes were applied. Use this revision or a successor that includes the fix when checking the production baseline.

## Ownership during adoption

The [application workflows](cloud-deployment.md) retain Cloud Run delivery. Nyx and Janus also set runtime configuration during deployment. Agree on ownership of individual fields and move sensitive values to secret references before transferring runtime settings to Terraform. Federation configuration, Firestore, KMS keys, secret objects and Scheduler remain outside the current modules.

Use the [Olympus adoption guide](https://github.com/DonalGeraghty/olympus-infra/blob/main/docs/adoption.md) for inventory, approval, bootstrap and import steps. Each state or cloud change requires explicit owner approval. A clean plan covers only configured resources. It cannot establish that the inventory is complete.

When ownership changes, update this page and the [roadmap](../roadmap.md) with the resource category, review date and sanitized evidence. Record significant transitions in the event history. Keep state, plans, credentials and live inventory private.
