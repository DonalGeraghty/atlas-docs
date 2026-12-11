# Roadmap

A small, evidence-driven backlog. Items below are proposed or unverified, not shipped features.

## Verify the current platform

- Confirm the three production workflows after service-account retirement and check feature-level regression results.
- Check reminder scheduler state and the default compute service account's dependencies and Editor grant.
- Verify that all three MCP tools work through the current ChatGPT connection.
- Reconcile Nyx and Praxis README drift against actual main-branch behavior.
- Confirm new habit state persists in habits/state and old check-ins are intentionally retained or cleared.

## Potential engineering improvements

- Split shared GitHub deployer into per-repository identities if stricter separation is useful.
- Consider migrating Janus deployment-time application secrets to runtime Secret Manager references.
- Consider durable finance snapshots only if instance-local refresh becomes a real operational problem.
- Expand Praxis to other domains only after defining separate scopes, explicit data contracts, authorization tests and a clear user need.
- Keep Atlas synchronized through focused updates when cross-project behavior changes; do not duplicate every code detail.

See [decisions](decisions/README.md) for accepted design choices and [operations](runbooks/operations.md) for verification.
