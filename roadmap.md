# Roadmap

The current setup and its verification evidence are in [system architecture](architecture/system.md), [Cloud Run releases](infrastructure/cloud-deployment.md) and [Olympus](infrastructure/olympus.md). This page tracks remaining work.

## Verify and recover

- Test all three Praxis tools through ChatGPT, including reconnect or renewal after token expiry.
- Verify reminder scheduling and delivery with a controlled subscription. The last regional Scheduler inventory found no jobs.
- Review effective IAM and the default compute identity's dependencies before reducing access.
- Check Firestore deletion safeguards, backup or point-in-time recovery coverage and restore in isolation.
- Rehearse a full recovery and test state lock contention. The existing Terraform recovery exercise covered reconnecting to production state from a clean checkout.

## Parked

- Kubernetes learning environment with a single local Nyx deployment. Cloud Run remains production.
- Production apply automation. Use the [reviewed manual apply procedure](https://github.com/DonalGeraghty/olympus-infra/blob/main/docs/production-plan.md#apply-an-approved-change) for deliberate changes.
- Further Terraform imports, per-repository deployer identities and expanded MCP scopes. Revisit when there is a specific operational need.
