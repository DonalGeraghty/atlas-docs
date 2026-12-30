# Janus API

Shared Go 1.26.5 REST backend. Owns account authentication, nutrition, habits, finance, provider selection, credentials and scoped integrations. The Go migration preserves existing HTTP and persistence contracts; the application is delivered as one binary.

| Code | Responsibility |
| --- | --- |
| cmd/janus | Canonical CLI entry point; root main.go remains a compatibility entry point |
| internal/app | HTTP server (net/http), account guards, storage, feature handlers, AI adapters and admin commands |
| internal/auth | Password hashing and legacy verification |
| internal/finance | Deterministic ledger classification and totals independent of HTTP/storage |
| internal/app/assets, internal/app/testdata | Embedded catalogues/contracts and migration fixtures |

Normal API clients use Janus JWTs. Dedicated external nutrition routes accept a separate scoped bearer credential; see [MCP integration](../integrations/mcp.md). Account deletion and generation guards remain important invariants. The Go runtime preserves legacy Python password hashes, JWT claims, Firestore paths and KMS credential versions; regression tests exercise migration compatibility.

Local development: Go 1.26.5+, `go run ./cmd/janus` (default port 5000); configure .env.example and Application Default Credentials as needed. `go run ./cmd/janus demo` starts a synthetic loopback-only demo with no real provider or Sheets calls. `go test ./...` and `go vet ./...` run locally; set FIRESTORE_EMULATOR_HOST to exercise Firestore compatibility. Production uses a non-root distroless image, port 8080 and /health. Production rejects missing JWT_SECRET_KEY and in-memory storage.

Account workspace preferences default to Nutrition enabled, Finance and Habits disabled for new accounts; missing settings on existing accounts default to enabled. They control display only, not API authorization or persistence.

Nutrition supports optional transient JPEG/PNG attachments and image-only meal queries on vision-capable models; [data ownership](../architecture/data.md#transient-meal-photos) describes the retention boundary. Finance behavior and administrator setup are in [finance integration](../integrations/finance.md). Provider credentials are encrypted with Cloud KMS, using the existing legacy-named keyring to preserve decryptability. Web Push reminder dispatch uses a separately provisioned scheduler and shared cron credential.

Sources: [README](https://github.com/DonalGeraghty/janus-api/blob/a8a3cfa901239699afa9914563db7660120fef69/README.md), [manifest](https://github.com/DonalGeraghty/janus-api/blob/a8a3cfa901239699afa9914563db7660120fef69/go.mod), [server](https://github.com/DonalGeraghty/janus-api/blob/a8a3cfa901239699afa9914563db7660120fef69/internal/app/server.go), [API contract](https://github.com/DonalGeraghty/janus-api/blob/a8a3cfa901239699afa9914563db7660120fef69/internal/app/testdata/api_contract.json), [regression tests](https://github.com/DonalGeraghty/janus-api/blob/a8a3cfa901239699afa9914563db7660120fef69/internal/app/server_test.go), [deployment workflow](https://github.com/DonalGeraghty/janus-api/blob/a8a3cfa901239699afa9914563db7660120fef69/.github/workflows/deploy.yml). Reviewed 2026-12-30.
