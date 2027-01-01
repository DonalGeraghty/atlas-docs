# Olympus and Terraform

Reviewed 2027-01-01. The [verified production plan](https://github.com/DonalGeraghty/olympus-infra/actions/runs/53191406135) checked **37 resources with no changes or drift**.

| Managed resources | Count |
| --- | ---: |
| Artifact Registry repositories | 3 |
| User-managed service accounts | 5 |
| API enablement records | 12 |
| Individual IAM grants | 14 |
| Cloud Run services | 3 |

The production state bucket has its own [bootstrap root](https://github.com/DonalGeraghty/olympus-infra/tree/main/bootstrap). Firestore, federation configuration, KMS keys, secret objects and Scheduler remain outside the current modules.

## Where to change runtime settings

Edit the [Nyx](https://github.com/DonalGeraghty/olympus-infra/blob/main/environments/production/nyx.tf), [Janus](https://github.com/DonalGeraghty/olympus-infra/blob/main/environments/production/janus.tf) or [Praxis](https://github.com/DonalGeraghty/olympus-infra/blob/main/environments/production/praxis.tf) definition for CPU, memory, scaling, ports and probes. Each app's [release workflow](cloud-deployment.md) controls its image. Private Terraform inputs select resources and supply project-specific configuration and secret references. Actual secret values live in Secret Manager.

## Production plans

The [operator guide](https://github.com/DonalGeraghty/olympus-infra/blob/main/docs/production-plan.md) covers GitHub checks, local plans and approved manual applies. GitHub runs the read-only plan on demand and schedules it for 07:17 UTC. The [first scheduled run](https://github.com/DonalGeraghty/olympus-infra/actions/runs/53161562558) passed against the earlier 35-resource baseline. [PR validation](https://github.com/DonalGeraghty/olympus-infra/blob/main/.github/workflows/validate.yml) uses mocked Terraform tests and Trivy with synthetic inputs. It has no production credentials.

## Cloud recovery

The production state and recovery copies live in separate private, versioned Cloud Storage buckets in the same project. Recovery copies include the private production inputs, backend file, bootstrap inputs and bootstrap state. A clean checkout downloaded these files and verified the then-current 34-resource baseline. The recovery copy was refreshed for the current inputs. A full rebuild and application data restore remain untested.

Use the [local production plan guide](https://github.com/DonalGeraghty/olympus-infra/blob/main/docs/production-plan.md#local-production-plan) to reconnect from another machine. Use the [adoption guide](https://github.com/DonalGeraghty/olympus-infra/blob/main/docs/adoption.md) for future imports or bootstrap recovery.

## Audit evidence

- The December live inventory confirmed the application services, registries and identities. Its regional Scheduler query found no jobs and Billing access was denied. See the [foundation and bootstrap history](../events/2026-12.md#2026-12-31--olympus-bootstrap).
- The IAM batch verified [14 direct grants](../events/2026-12.md#2026-12-31--olympus-bootstrap) against live policies. The work did not establish effective access across inherited or conditional policies.
- The [January history](../events/2027-01.md) records each Cloud Run import and its validation.
