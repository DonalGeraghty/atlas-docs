# Cloud operations, reliability and costs

Reviewed 2026-12-11. This page describes operational checks and recommendations, not an assertion that alerts, backups or budgets are configured.

## Inventory and diagnostics

```bash
gcloud services list --enabled --project="$PROJECT_ID"
gcloud run services list --project="$PROJECT_ID" --region="$REGION"
gcloud run revisions list --service="$SERVICE" --project="$PROJECT_ID" --region="$REGION"
gcloud artifacts repositories list --project="$PROJECT_ID" --location="$REGION"
gcloud firestore databases list --project="$PROJECT_ID"
gcloud secrets list --project="$PROJECT_ID"
gcloud kms keyrings list --project="$PROJECT_ID" --location="$REGION"
gcloud scheduler jobs list --project="$PROJECT_ID" --location="$REGION"
```

Inspect Cloud Run revision status, traffic, request errors, latency, instance count, CPU and memory. Cloud Logging supports request and container diagnostics; filter by service, revision and time. Avoid raw headers, tokens, user IDs and personal payloads in logs or documentation. Verify log retention and exclusions. Audit logs and custom Monitoring alerts must be checked rather than assumed active.

## Scheduler and asynchronous work

The existing reminder design uses a separately provisioned Cloud Scheduler job (legacy name nyx-push-reminders), historically every five minutes, calling Janus's internal push endpoint using a shared cron credential. Verify actual schedule, state, target and latest execution; do not display the credential. Test authorized reminder delivery with a controlled subscription. The deployment workflow does not provision this job.

## Cost drivers and safeguards

| Component | Main usage to review |
| --- | --- |
| Cloud Run | CPU/memory allocation, requests, instance count, execution duration, outbound traffic |
| Firestore | Reads, writes, deletes, stored data, indexes, backups/exports |
| Artifact Registry | Stored image layers and transfer; review cleanup policy before deleting rollback images |
| Secret Manager and KMS | Secret versions/access operations, key versions and crypto operations |
| Cloud Scheduler | Job count and executions |
| Logging / Monitoring | Ingested and retained logs, chargeable metrics |
| External AI and Auth0 | Separate provider billing/limits, not necessarily on GCP bill |

Review actual Billing reports by service and SKU; no cost or free-tier estimate is asserted. Configure budget notifications if absent; budgets are alerts, not hard spending caps. Set appropriate instance and application request limits. Track cold-start latency against the benefits of scale-to-zero. Avoid high-cardinality personal labels in telemetry.

## Reliability and recovery

- Verify Firestore backup/PITR policy and periodically test a recovery approach using isolated data.
- Retain the KMS key and usable key versions required to decrypt existing records; backup alone does not replace key availability.
- Preserve known-good images/revisions and document rollback compatibility.
- Finance snapshots are instance-local; restart or scale-out may require sync. Do not treat them as durable.
- Verify current service accounts, IAM grants, Scheduler, OAuth denial and end-to-end tools after infrastructure changes.
- Maintain a minimal recovery checklist with configuration names and resource relationships; keep credentials in secure storage outside Git.

Potential next steps: budget and error alerts, retention review, backup/restore test, default compute role audit, per-repository deployer isolation, Janus runtime-secret migration.

See [operations runbook](../runbooks/operations.md), [Firestore](firestore.md), [IAM](service-accounts.md), [deployment](cloud-deployment.md).
