# Janus API

Shared Python/Flask REST backend. Owns account authentication, nutrition, habits, finance, provider selection, credentials and scoped integrations.

- routes/: HTTP contracts and request handling.
- core/: business rules, validation, accounting and agent queries.
- services/: Firebase persistence, finance sync, provider adapters and integrations.
- scripts/: one-time administrator tasks.
- tests/: unit, contract and regression coverage.

Normal API clients use Janus JWTs. Dedicated external nutrition routes accept a separate scoped bearer credential; see [MCP integration](../integrations/mcp.md). Account deletion and generation guards are important invariants.

Local development uses Python 3.11 in CI, requirements.txt, a virtual environment and python app.py (default port 5000). Use python run_demo.py for a synthetic, loopback-only demo with no real cloud/provider calls. Run python -m unittest discover -s tests -v. Production container uses port 8080 and /health.

Finance behavior is documented in [finance integration](../integrations/finance.md). Provider credentials are encrypted with Cloud KMS, using the existing legacy-named keyring to preserve decryptability. Web Push reminder dispatch uses a separately provisioned scheduler and shared cron credential; verify scheduler configuration after infrastructure changes.

Sources: [Janus](https://github.com/DonalGeraghty/janus-api), [API contract fixture](https://github.com/DonalGeraghty/janus-api/blob/main/tests/fixtures/api_contract.json), [workflow](https://github.com/DonalGeraghty/janus-api/blob/main/.github/workflows/deploy.yml), [historical detailed README](https://github.com/DonalGeraghty/janus-api/blob/1009b7bc9fba374c985716acc3f6d13e64e0d92a/README.md). Reviewed 2026-12-11.
