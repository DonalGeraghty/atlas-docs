# Cloud deployment and configuration

Reviewed 2027-01-01 against the linked workflow source. All three applications build Docker images and update their existing Cloud Run service image from `main`. [Olympus](olympus.md#where-to-change-runtime-settings) owns the runtime settings. Production services must already exist before an image release can update them.

| Application | Workflow | Verification in the workflow |
| --- | --- | --- |
| Nyx | [Release](https://github.com/DonalGeraghty/nyx-ui/blob/9c3efde/.github/workflows/deploy-gcp.yml) | Frontend, bundle and redirect checks, then `/health` |
| Janus | [Checks](https://github.com/DonalGeraghty/janus-api/blob/aa0f99b/.github/workflows/ci.yml) and [release](https://github.com/DonalGeraghty/janus-api/blob/aa0f99b/.github/workflows/deploy.yml) | Go tests with the Firestore emulator and a container build, then `/health` |
| Praxis | [Checks](https://github.com/DonalGeraghty/praxis-mcp/blob/49c3798/.github/workflows/test.yml) and [release](https://github.com/DonalGeraghty/praxis-mcp/blob/49c3798/.github/workflows/deploy.yml) | Go tests and build, then ready revision reporting |

GitHub Actions uses [Workload Identity Federation](../deployments/github-actions.md) to push commit-tagged images to Artifact Registry and update the service. Nyx also publishes a `latest` tag. Use the image digest and Cloud Run revision for precise rollback evidence.

## Configuration catalogue

| Setting | Where it belongs |
| --- | --- |
| GitHub federation provider and deployer account | Actions variables `GCP_WORKLOAD_IDENTITY_PROVIDER` and `GCP_SERVICE_ACCOUNT` |
| Nyx's public API origin | Build-time `VITE_JANUS_API_URL` |
| Janus session signing key | Pinned Secret Manager version referenced by the runtime |
| Praxis Auth0 issuer, audience, owner and client | Private runtime settings. See [Auth0 setup](../integrations/auth0-setup.md) |
| Praxis upstream nutrition credential | Secret Manager reference |

## Reviewed release evidence

| Release | Verified result |
| --- | --- |
| [Nyx, 1 Jan 2027](https://github.com/DonalGeraghty/nyx-ui/actions/runs/53180352241) | Image-only update and `/health` passed. Checked runtime metadata matched the pre-release snapshot |
| [Janus, 1 Jan 2027](https://github.com/DonalGeraghty/janus-api/actions/runs/53186809886) | Image-only update and `/health` passed. The pinned signing-key reference stayed in place |
| [Praxis, 29 Dec 2026](https://github.com/DonalGeraghty/praxis-mcp/actions/runs/52634662656) | Image update and ready revision reporting passed |

Use the [operational runbook](../runbooks/operations.md) for feature-level verification and rollback. See [December](../events/2026-12.md) and [January](../events/2027-01.md) for earlier releases and migrations.
