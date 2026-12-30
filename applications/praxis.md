# Praxis MCP

Single-owner, read-only MCP gateway for external AI clients. Praxis Connect V2 is the current ChatGPT-facing integration (previously Praxis Connect). The Go 1.26.5 application uses the official MCP Go SDK, stateless Streamable HTTP at /mcp, net/http and golang-jwt/jwt/v5. It has no database or AI provider calls.

| Code | Responsibility |
| --- | --- |
| main.go, config.go | Validate configuration before listening; HTTP server and graceful shutdown |
| server.go | MCP tool registration, read-only metadata and request bounds |
| auth.go | OAuth metadata, JWT and JWKS verification; separate private bearer mode |
| janus.go | Bounded HTTPS client for scoped upstream nutrition reads |

The three tool names and arguments remain unchanged; see [MCP integration](../integrations/mcp.md) for the routes and limits. OAuth mode rejects the static bearer credential. Private bearer mode is for controlled testing, never a public fallback.

Local: Go 1.26.5+, `go test ./...`, `go vet ./...`, `go build .`; securely export required variables from .env.example, then `go run .` (default port 8080). The process does not load .env automatically. Tests use synthetic data and local HTTPS servers. CI checks races, vet, formatting and image build; deployment repeats race tests and vet before cloud authentication, then updates the existing Cloud Run image without replacing runtime settings. The container runs a static non-root binary in a distroless image.

The migration keeps the OAuth and upstream contract; [authentication](../security/authentication.md) explains the signing-key cache and [MCP integration](../integrations/mcp.md) documents bounds. The [local migration verification and startup benchmark](../events/2026-12.md#2026-12-29--praxis-go-migration-local-verification) records contract parity and the reported Docker timing comparison. Source, local tests and workflow success do not establish current connector access or a measured Cloud Run performance improvement.

Sources: [README](https://github.com/DonalGeraghty/praxis-mcp/blob/a48007ca73dcda3ced54705ba12a68bdae5ab7ed/README.md), [manifest](https://github.com/DonalGeraghty/praxis-mcp/blob/a48007ca73dcda3ced54705ba12a68bdae5ab7ed/go.mod), [server](https://github.com/DonalGeraghty/praxis-mcp/blob/a48007ca73dcda3ced54705ba12a68bdae5ab7ed/server.go), [OAuth gate](https://github.com/DonalGeraghty/praxis-mcp/blob/a48007ca73dcda3ced54705ba12a68bdae5ab7ed/auth.go), [upstream client](https://github.com/DonalGeraghty/praxis-mcp/blob/a48007ca73dcda3ced54705ba12a68bdae5ab7ed/janus.go), [server tests](https://github.com/DonalGeraghty/praxis-mcp/blob/a48007ca73dcda3ced54705ba12a68bdae5ab7ed/server_test.go), [OAuth tests](https://github.com/DonalGeraghty/praxis-mcp/blob/a48007ca73dcda3ced54705ba12a68bdae5ab7ed/auth_test.go), [deployment workflow](https://github.com/DonalGeraghty/praxis-mcp/blob/a48007ca73dcda3ced54705ba12a68bdae5ab7ed/.github/workflows/deploy.yml). Reviewed 2026-12-30.
