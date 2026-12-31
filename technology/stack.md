# Technology inventory

Janus and Praxis dependency declarations reviewed 2026-12-30; Nyx inventory retained from 2026-12-11. Versions below describe manifest constraints, not necessarily every resolved runtime package. Consult lockfiles and deployed image provenance for exact versions.

| Layer | Technologies |
| --- | --- |
| Nyx runtime | Node 24.18.0 for build, React 19, React Router 7, Vite 8, nginx |
| UI / visualization | JavaScript ES modules, D3 7, Recharts 3, Lucide React, React Markdown |
| Nyx testing | Vitest 4, ESLint 9, Testing Library, jsdom |
| Janus | Go 1.26.5, net/http, godotenv, shopspring/decimal |
| Persistence | Google Cloud Go Firestore SDK, Google API client, OAuth2/ADC |
| Janus security | golang-jwt/jwt/v5, x/crypto, Cloud KMS Go SDK, webpush-go |
| AI integrations | OpenAI, Anthropic, Mistral via provider-specific HTTPS/JSON adapters |
| Praxis | Go 1.26.5, official MCP Go SDK v1.9.1, net/http, golang-jwt/jwt/v5 |
| Backend testing and images | go test -race, go vet, gofmt, Firestore emulator (Janus); static Go binaries in non-root distroless containers |
| Protocols | HTTPS, REST/JSON, MCP streamable HTTP, OAuth 2, JWT, OIDC |
| Infrastructure | Google Cloud Run, Artifact Registry, Firestore, KMS, Secret Manager, Scheduler, IAM |
| [Olympus](../infrastructure/olympus.md) | Terraform 1.12.2 in CI, Google provider 7.30.0, mocked Terraform tests, Python plan checks and Bash inventory script (reviewed 2026-12-31) |
| Delivery | Git, GitHub Actions, Docker, Google Cloud CLI, Workload Identity Federation |
| Documentation | Markdown, Mermaid, GitHub, Atlas |

Use npm ci for reproducible Nyx installations; go.mod and go.sum are the dependency sources for Janus and Praxis. Nyx dependencies were last reviewed 2026-12-11. Do not copy model version strings into every document; current defaults and adapters live in Janus.

Sources: [Nyx package.json](https://github.com/DonalGeraghty/nyx-ui/blob/main/package.json), [Node version](https://github.com/DonalGeraghty/nyx-ui/blob/main/.nvmrc), [Janus Go manifest](https://github.com/DonalGeraghty/janus-api/blob/a8a3cfa901239699afa9914563db7660120fef69/go.mod), [Praxis Go manifest](https://github.com/DonalGeraghty/praxis-mcp/blob/a48007ca73dcda3ced54705ba12a68bdae5ab7ed/go.mod).
