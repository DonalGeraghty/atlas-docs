# External AI / MCP integration

Reviewed 2026-12-30. The owner previously reported successful ChatGPT nutrition retrieval. The current Go server exposes three read-only nutrition tools. The [release evidence](../infrastructure/cloud-deployment.md#reviewed-release-evidence) covers the deployment. Current connector checks remain on the [roadmap](../roadmap.md).

```mermaid
sequenceDiagram
    participant U as Owner
    participant N as Nyx
    participant J as Janus
    participant A as Auth0
    participant C as ChatGPT
    participant P as Praxis
    U->>N: Generate nutrition token
    N->>J: Authenticated token issuance
    J-->>N: Raw token once
    Note over P,J: Operator provisions token securely in Secret Manager
    C->>A: OAuth authorization
    A-->>C: Signed access token
    C->>P: MCP tool call with access token
    P->>P: Verify owner, client, scope and signature
    P->>J: Scoped upstream bearer request
    J-->>P: Recorded nutrition
    P-->>C: Tool result
```

| MCP tool | Janus GET endpoint |
| --- | --- |
| get_today_nutrition | /api/v1/external-llm/nutrition/today |
| get_daily_nutrition(date) | /api/v1/external-llm/nutrition/daily?date=YYYY-MM-DD |
| get_nutrition_history(start,end) | /api/v1/external-llm/nutrition/history?start=YYYY-MM-DD&end=YYYY-MM-DD |

Calendar dates use Europe/Dublin; maximum history 31 inclusive days. Daily responses contain date, timezone, entry_count, data_status, totals and recorded items; history omits individual entries. More than 500 entries on a day returns an error rather than truncated totals. No raw source messages, write operations or provider calls. `no_entries` means no recorded entries. Praxis checks dates before contacting Janus and limits MCP request bodies to 1 MiB and upstream responses to 8 MiB of a single JSON object. Its reused HTTP client has a 15-second timeout and does not follow redirects or expose upstream error bodies. Praxis responses use Cache-Control: no-store; Janus external nutrition responses likewise use no-store.

## ChatGPT connectors

Connector naming refreshed 2026-12-30 from the Praxis README; subscription and usage are owner-reported.

| Connector | Purpose | Ownership | Cost |
| --- | --- | --- | --- |
| [Praxis Connect V2](../applications/praxis.md) | Retrieve recorded nutrition from Nyx through Janus | Self-developed | No separate connector subscription |
| Fitness AI Connector | Retrieve Garmin activity, workouts and fitness data | Third-party | Paid recurring subscription |

Fitness AI Connector is an independent external dependency connected directly to ChatGPT, not part of the self-hosted application infrastructure. It does not extend the Praxis nutrition API. Subscription billing details are maintained privately.

## Setup reference

For the purpose of each setting, reconstruction steps and common errors, see [Auth0 and Praxis configuration explained](auth0-setup.md).

1. Deploy Janus external nutrition endpoints; generate token in Nyx Account. Store it in Secret Manager and attach access to the Praxis runtime identity.
2. Configure Auth0 custom API with RS256, resource identifier equal to exact HTTPS MCP URL including /mcp, nutrition:read permission, resource parameter compatibility, and a predefined user-delegated OAuth client. Restrict access to the owner; do not allow public signup for this design.
3. Configure authorization-code flow with S256 PKCE, authorized callback URLs from the actual client, and token endpoint client authentication matching that client.
4. Configure Praxis variables PRAXIS_AUTH_MODE=oauth, PRAXIS_OAUTH_ISSUER (trailing slash), PRAXIS_OAUTH_RESOURCE, PRAXIS_OAUTH_SUBJECT and PRAXIS_OAUTH_CLIENT_ID. Keep actual values outside this repository.
5. Verify private service, public OAuth metadata, rejection of missing/wrong tokens and the legacy bearer token. Only then permit external Cloud Run invocation with application OAuth gate intact.
6. Connect the ChatGPT custom MCP integration using OAuth and exact resource URL; authorize the owner, test all three tools.

See [authentication](../security/authentication.md) and [operational troubleshooting](../runbooks/operations.md).

Sources: [Praxis server](https://github.com/DonalGeraghty/praxis-mcp/blob/a48007ca73dcda3ced54705ba12a68bdae5ab7ed/server.go), [OAuth gate](https://github.com/DonalGeraghty/praxis-mcp/blob/a48007ca73dcda3ced54705ba12a68bdae5ab7ed/auth.go), [Janus route](https://github.com/DonalGeraghty/janus-api/blob/a8a3cfa901239699afa9914563db7660120fef69/internal/app/nutrition.go), [OAuth implementation PR](https://github.com/DonalGeraghty/praxis-mcp/pull/3).
