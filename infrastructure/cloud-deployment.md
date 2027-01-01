# Cloud deployment and configuration

Janus and Praxis workflow details reviewed 2026-12-30. Nyx image-only release verified 2027-01-01.

For the GitHub-side workflow and the step-by-step OIDC/WIF exchange, see [GitHub Actions delivery guide](../deployments/github-actions.md).

Application repositories control Cloud Run releases. Nyx and Praxis update their existing service images. Olympus manages [Nyx runtime settings](olympus.md#nyx-cloud-run-adoption) and [Praxis runtime settings](olympus.md#praxis-cloud-run-adoption). Janus still sets runtime configuration during deployment.

## Image delivery

| Repository | Artifact Registry repository / image | Cloud Run service |
| --- | --- | --- |
| nyx-ui | nyx/nyx | nyx |
| janus-api | janus-api/janus-api | janus-api |
| praxis-mcp | praxis-mcp/praxis-mcp | praxis-mcp |

Images use REGION-docker.pkg.dev/PROJECT_ID/REPOSITORY/IMAGE:COMMIT_SHA. Nyx also publishes latest; production uses the commit-tagged image. A tag is not an immutable digest; record image digest and revision for precise provenance.

```mermaid
sequenceDiagram
    participant G as GitHub Actions
    participant W as Google federation / IAM
    participant R as Artifact Registry
    participant C as Cloud Run
    G->>G: Test and build (ordering varies)
    G->>W: Exchange GitHub OIDC identity
    W-->>G: Short-lived deployer credentials
    G->>R: Push commit-tagged image
    G->>C: Deploy image / update service
    C->>R: Pull image
    C->>C: Start new revision with runtime identity
    G->>C: Verify health or revision readiness
```

Janus and Praxis build before cloud authentication; Nyx authenticates before image build and excludes generated credential files using .dockerignore. Current CI builds use GitHub-hosted runners and Docker, not Cloud Build source deployment. Deployment jobs run on main. Initial resources must already be provisioned; Praxis specifically updates the existing service image only.

## Configuration catalogue

| Location | Variable / setting | Purpose |
| --- | --- | --- |
| All application Actions variables | GCP_WORKLOAD_IDENTITY_PROVIDER, GCP_SERVICE_ACCOUNT | Federation and deployment identity |
| Nyx build variable | VITE_JANUS_API_URL | Public API origin, optional override |
| Janus Secret Manager reference | JWT_SECRET_KEY | Sign account sessions |
| Janus Actions secrets | VAPID_PRIVATE_KEY, VAPID_PUBLIC_KEY, VAPID_SUBJECT, PUSH_CRON_SECRET | Web Push and scheduler configuration |
| Janus runtime | JANUS_ENV, OPENAI_MODEL, MISTRAL_MODEL, ANTHROPIC_MODEL | Environment/model defaults (FLASK_ENV remains a legacy fallback in code) |
| Janus runtime | FINANCE_SHEETS_SERVICE_ACCOUNT, AI_KMS_KEY_NAME | Reader and encryption resource references |
| Praxis runtime | JANUS_API_URL, PRAXIS_AUTH_MODE | Upstream endpoint and authorization mode |
| Praxis runtime | PRAXIS_OAUTH_ISSUER, PRAXIS_OAUTH_RESOURCE, PRAXIS_OAUTH_SUBJECT, PRAXIS_OAUTH_CLIENT_ID | Exact OAuth resource/owner/client configuration |
| Praxis Secret Manager reference | JANUS_NUTRITION_TOKEN | Active upstream credential |
| Praxis Secret Manager reference | PRAXIS_ACCESS_TOKEN | Historical private bearer-mode credential; unused by OAuth gate |

The two Praxis secrets were provisioned during initial setup; verify current attachments and remove unused credential only after confirming no dependency. Auth0 client secret belongs to ChatGPT OAuth client configuration, not Praxis.

On 2027-01-01, Janus switched its signing key to a pinned Secret Manager version. The owner confirmed the version contained the existing key. Cloud Run reported the new revision ready and `/health` returned HTTP 200. Session continuity still needs a user check. Web Push and scheduler settings were outside this change. The current Janus workflow preserves the reference when no signing key is supplied through Actions. The [image-only workflow](https://github.com/DonalGeraghty/janus-api/pull/61) remains a draft.

## Deployment and rollback

1. Confirm required APIs, registry, runtime identity, permissions and referenced configuration exist.
2. Merge reviewed application PR to main; inspect actual Actions jobs and test output.
3. Verify deployed image/revision and traffic; Nyx and Janus check /health, Praxis readiness alone is not an authenticated end-to-end check.
4. Test user-facing features and authorization boundaries, including Scheduler and all MCP tools.
5. Record a sanitized release outcome. For rollback, select known-good revision only after confirming schema and authorization compatibility.

A Cloud Run revision is an immutable configuration snapshot. Changes to attached secret versions may require a new revision or new instances depending on reference type. Do not assume changing a secret updates every running instance instantly. Do not switch a publicly invokable Praxis service back to bearer mode without revoking public invocation first.

Sources: [Nyx workflow](https://github.com/DonalGeraghty/nyx-ui/blob/main/.github/workflows/deploy-gcp.yml), [Janus workflow](https://github.com/DonalGeraghty/janus-api/blob/main/.github/workflows/deploy.yml), [Praxis workflow](https://github.com/DonalGeraghty/praxis-mcp/blob/main/.github/workflows/deploy.yml), [Praxis configuration](https://github.com/DonalGeraghty/praxis-mcp/blob/main/.env.example). See [CI/CD](../deployments/ci-cd.md).
