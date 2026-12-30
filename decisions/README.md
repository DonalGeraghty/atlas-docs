# Architecture decision records

These records explain significant choices, not every code change. Initial entries summarize the December 2026 design from repository evidence and owner-reported changes.

## ADR-001 — Separate frontend, backend and external AI gateway

Status: accepted / implemented.

Context: Nyx consolidates personal management features; external AI clients need a narrower interface than the full account API.

Decision: keep Nyx as browser UI, Janus as authoritative application backend and Praxis as a separate read-only MCP gateway. Do not expose Firestore or a full Janus JWT to an external AI client.

Consequences: clearer boundaries, independent deployment and more explicit authorization; additional service and network hop. Future MCP domains require explicit scoped APIs, not generic access.

Evidence: [Janus PR 49](https://github.com/DonalGeraghty/janus-api/pull/49), [Praxis OAuth PR 3](https://github.com/DonalGeraghty/praxis-mcp/pull/3), [system architecture](../architecture/system.md).

## ADR-002 — Federated CI/CD instead of persistent cloud keys

Status: accepted / implemented in workflow source; post-cleanup live verification outstanding.

Context: legacy service accounts and persistent JSON keys accumulated across projects.

Decision: GitHub OIDC/Workload Identity Federation with main-branch restriction, separate runtime accounts and resource-scoped grants. Provision infrastructure separately from delivery. Reuse a shared deployer for now.

Consequences: no long-lived deployment key required; explicit federation configuration and IAM dependencies; shared deployer privileges remain a cross-repository trust consideration.

Evidence: [Janus PR 50](https://github.com/DonalGeraghty/janus-api/pull/50), [Praxis PR 2](https://github.com/DonalGeraghty/praxis-mcp/pull/2), [Nyx PR 29](https://github.com/DonalGeraghty/nyx-ui/pull/29), [CI/CD](../deployments/ci-cd.md).

## ADR-003 — Independent OAuth and upstream nutrition credentials

Status: accepted / implemented.

Context: external MCP clients need supported OAuth, while Janus should grant only account-scoped nutrition reads.

Decision: Auth0 issues external access tokens validated at Praxis. Praxis uses a distinct revocable nutrition token against Janus. Single-owner authorization; no static fallback in OAuth mode.

Consequences: independent credential lifecycle and narrow data access; extra identity provider and configuration. Not suitable for multi-user sharing without redesign.

Evidence: [Praxis PR 3](https://github.com/DonalGeraghty/praxis-mcp/pull/3), [authentication](../security/authentication.md).

## ADR-004 — Preserve the authoritative finance workbook

Status: accepted / implemented.

Decision: keep Google Sheets authoritative and read-only to Janus; use deterministic server-side calculations and per-account approved workbook access.

Consequences: no application writes to ledger; snapshot must be refreshed, especially after restart; AI reporting uses bounded calculated evidence.

Evidence: [finance integration](../integrations/finance.md).

## ADR-005 — Neutral habit storage naming

Status: accepted / merged in source.

Decision: replace the legacy aether/state collection with habits/state after the owner intentionally cleared old state. No migration or fallback.

Consequences: old revisions and orphan check-ins require attention; public API stays the same.

Evidence: [Janus PR 52](https://github.com/DonalGeraghty/janus-api/pull/52), [data ownership](../architecture/data.md).

## ADR-006 — Public cross-project documentation

Status: accepted.

Decision: Atlas owns shared documentation; app READMEs focus on repository-local setup and responsibilities. Public documentation contains no credentials, private records or sensitive operational values.

Consequences: portfolio-friendly, easier cross-project onboarding, but requires disciplined source verification and redaction.

Evidence: [Atlas index](../README.md), [agent instructions](../AGENTS.md).

## ADR-007 — Apply financial policy at entry, not report time (2026-12-18)

Status: accepted; implemented in Janus main and successful deployment workflow recorded. Nyx implementation and live feature behavior not re-audited on 2026-12-30.

Decision: Dot and reconciliation assistants classify the ledger once. Janus validates and aggregates explicit type, category, amount, month and inclusion fields. Nyx displays the results. Refunds offset category expenditure; sinking contributions are recognised once by ledger flags. Legacy rules/history are retained but no longer affect reports.

Consequences: one auditable source, deterministic reports and fewer dependencies; incorrect classifications must be corrected at source. See [finance integration](../integrations/finance.md).


## ADR-008 — Go backend and MCP runtime (recorded 2026-12-30)

Status: implemented in both main branches; deployment workflows successful.

Decision: deliver Janus and Praxis as separately deployed Go binaries in non-root distroless containers. Preserve existing HTTP contracts, Firestore paths, password/session/KMS compatibility and the narrow MCP OAuth/upstream token boundary. Retain the single shared Janus application package where handlers need common state; isolate auth and ledger calculations.

Consequences: Go manifests, tests and CLI replace Python setup. Migration parity tests and contract fixtures protect compatibility. Validate production behavior and measure any performance improvement rather than assuming it.

Evidence: [Janus source](https://github.com/DonalGeraghty/janus-api/blob/a8a3cfa901239699afa9914563db7660120fef69/README.md), [Praxis source](https://github.com/DonalGeraghty/praxis-mcp/blob/a48007ca73dcda3ced54705ba12a68bdae5ab7ed/README.md), [release evidence](../deployments/ci-cd.md#reviewed-release-evidence).
