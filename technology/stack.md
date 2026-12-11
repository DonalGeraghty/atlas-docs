# Technology inventory

Dependency declarations reviewed 2026-12-11. Versions below describe manifest constraints, not necessarily every resolved runtime package. Consult lockfiles and deployed image provenance for exact versions.

| Layer | Technologies |
| --- | --- |
| Nyx runtime | Node 24.18.0 for build, React 19, React Router 7, Vite 8, nginx |
| UI / visualization | JavaScript ES modules, D3 7, Recharts 3, Lucide React, React Markdown |
| Nyx testing | Vitest 4, ESLint 9, Testing Library, jsdom |
| Janus | Python 3.11 in CI, Flask 3.1.0, Flask-CORS, python-dotenv, Pydantic |
| Persistence | Firebase Admin SDK, Google Cloud Firestore, google-auth |
| Janus security | PyJWT, Cloud KMS, Web Push / pywebpush |
| AI integrations | OpenAI, Anthropic, Mistral SDKs |
| Praxis | Python 3.12, mcp >=1.26,<2, httpx >=0.28,<1, Uvicorn, PyJWT with crypto |
| Protocols | HTTPS, REST/JSON, MCP streamable HTTP, OAuth 2, JWT, OIDC |
| Infrastructure | Google Cloud Run, Artifact Registry, Firestore, KMS, Secret Manager, Scheduler, IAM |
| Delivery | Git, GitHub Actions, Docker, Google Cloud CLI, Workload Identity Federation |
| Documentation | Markdown, Mermaid, GitHub, Atlas |

Use npm ci for reproducible Nyx installations; Python manifests are the dependency source for Janus and Praxis. Do not copy model version strings into every document; current defaults and adapters live in Janus.

Sources: [Nyx package.json](https://github.com/DonalGeraghty/nyx-ui/blob/main/package.json), [Node version](https://github.com/DonalGeraghty/nyx-ui/blob/main/.nvmrc), [Janus requirements](https://github.com/DonalGeraghty/janus-api/blob/main/requirements.txt), [Praxis requirements](https://github.com/DonalGeraghty/praxis-mcp/blob/main/requirements.txt).
