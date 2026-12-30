# Auth0 and Praxis: configuration explained

Reviewed 2026-12-30. This is a reconstruction and learning guide for the single-owner Praxis Connect V2 integration. The expected configuration follows the [MCP setup reference](mcp.md) and current Praxis source; the live Auth0 dashboard was not independently inspected. Dashboard labels may vary. All examples are synthetic.

## Roles and flow

Auth0 is the authorization server; ChatGPT is the OAuth client; Praxis is the resource server; Janus is a separate upstream API. OAuth delegates access, JWT is a token format, and OpenID Connect adds identity features to OAuth. An ID token is not an API access token.

1. ChatGPT discovers the protected MCP resource and its authorization server.
2. The browser sends the owner to Auth0 to authenticate and authorize the requested scope.
3. Auth0 redirects an authorization code to the registered callback. ChatGPT exchanges the code and PKCE verifier at the token endpoint, authenticating the client if required.
4. ChatGPT sends the access token in the HTTP Authorization: Bearer header.
5. Praxis checks signature, issuer, audience, required claims, owner, client and scope before dispatching an MCP tool.
6. Praxis calls Janus with a separate scoped nutrition token. ChatGPT never receives that upstream credential.

## Auth0: APIs

Create a custom API for the Praxis MCP resource.

| Setting | What it is and why it matters | Praxis behavior / incorrect configuration |
| --- | --- | --- |
| API name | Human-readable dashboard label, not a security identifier. | Changing the label alone does not affect validation. |
| Identifier / audience | Unique identifier for the protected resource; use the exact HTTPS MCP URL including /mcp, e.g. https://praxis.example/mcp. This prevents a token intended for another API being reused here. | PRAXIS_OAUTH_RESOURCE must match; a mismatched aud claim yields 401. |
| Signing algorithm: RS256 | RSA public-key signatures with SHA-256. Auth0 holds the signing private key; Praxis verifies with a public key. Signing is not encryption. | Only RS256 is accepted. An HS256 token or incorrect signature is rejected. |
| Permission: nutrition:read | OAuth scope defining the delegated operation. Request and grant it to the authorized user/client. | Praxis requires the exact string in the space-separated scope claim; permissions in a different claim alone are not sufficient. |
| Resource parameter compatibility | The OAuth resource parameter identifies the intended API during authorization and token exchange. Configure Auth0 to support the client's resource request so it issues an access token for this API, not an unrelated resource. | The gate checks the resulting audience, not the original authorization request. A mismatch fails authorization or yields 401. |
| Access token lifetime | Limits how long a stolen bearer token can be used; shorter lifetimes increase renewal frequency. | exp is required and expired tokens fail validation. Keep clocks synchronized; no custom leeway is configured. |

## Auth0: Applications

Use a predefined user-delegated OAuth client matching the actual ChatGPT connector. Keep registration restricted to the intended owner.

| Setting | What it is and why it matters | Praxis behavior / incorrect configuration |
| --- | --- | --- |
| Client ID | Public identifier of the OAuth application, distinct from the user and API identifiers. | The JWT azp (authorized party) claim must equal PRAXIS_OAUTH_CLIENT_ID; another client is rejected. |
| Client secret | Credential used by a confidential client to prove its identity to the token endpoint. Not an API bearer token or signing key. | Configured on the OAuth client side, not in Praxis. Wrong or missing required secret causes token exchange failure. Never commit it. |
| Application type / token endpoint authentication method | Determines whether and how the client authenticates during code exchange (e.g. client_secret_basic, client_secret_post or none for a public client). Match the actual client capability; do not assume one method from source alone. | A mismatch typically prevents token issuance, before any Praxis request. |
| Authorization code grant | Browser-based delegated authorization; the client exchanges a short-lived code for tokens instead of receiving access tokens in the browser redirect. | Praxis expects a user-delegated token and explicitly rejects gty=client-credentials. |
| PKCE S256 | The client generates a random code verifier, sends its SHA-256 challenge at authorization, and proves possession of the verifier when exchanging the code. Mitigates intercepted-code redemption. | Enforced at the authorization server, not by Praxis. Missing or incorrect verifier causes token exchange failure. |
| Allowed callback URLs | Exact permitted redirect destinations after login. Copy the callback supplied by the actual ChatGPT connector; do not guess or use broad wildcards. | Wrong URL prevents authorization or code delivery. Praxis does not process the callback. |
| Connections / user access | Auth0 connections determine which identity sources can authenticate. Restrict signup and access for this single-owner design. | Even a successfully authenticated different user is rejected by the Praxis subject check. |
| Refresh tokens (if enabled) | Allow a client to obtain new access tokens without repeating interactive login. Their issuance depends on Auth0/client settings and requested scopes. | Praxis accepts access tokens only, not refresh tokens. Actual refresh configuration is unverified. For recurring reconnects or oauth_refresh_token_missing, check whether Auth0 allows Refresh Token grants/offline access and the client requests offline_access and can retain/rotate refresh tokens. Praxis accepts only access tokens and does not issue, store or redeem refresh tokens; reconnect failures at the token-exchange layer cannot be repaired by changing the upstream Janus token. |

OAuth state helps bind the callback to the initiating browser transaction and mitigate request forgery; it is handled by the OAuth client, not the Praxis gate. A login succeeding does not by itself prove API authorization.

## Praxis: Cloud Run runtime configuration

Set the following environment variables on the Praxis service using private deployment configuration. These are names and example values, not a live inventory.

| Variable | Purpose and technical effect | Failure mode |
| --- | --- | --- |
| PRAXIS_AUTH_MODE=oauth | Selects the OAuth branch of the Go authorization gate rather than private static bearer mode; OAuth tool metadata advertises nutrition:read. | Invalid mode fails startup; bearer mode is not the production OAuth design and has no OAuth discovery. |
| PRAXIS_OAUTH_ISSUER=https://tenant.example/ | Trusted Auth0 issuer (iss), with trailing slash; also the base URL for public signing keys. | Invalid URL or missing slash fails configuration; incorrect issuer or key lookup causes rejection. |
| PRAXIS_OAUTH_RESOURCE=https://praxis.example/mcp | Expected aud and canonical protected resource; also determines the resource metadata URL. | Invalid URL or missing /mcp suffix fails configuration; wrong audience yields 401. |
| PRAXIS_OAUTH_SUBJECT | Exact authorized user's sub claim, an opaque provider identifier, not an email address. | Missing value fails startup; a different user yields 401. Never publish the real identifier. |
| PRAXIS_OAUTH_CLIENT_ID | Exact expected authorized party (azp). | Missing value fails startup; incorrect client yields 401. |
| JANUS_API_URL | Upstream Janus API base URL. | Incorrect URL prevents nutrition retrieval even if OAuth succeeds. |
| JANUS_NUTRITION_TOKEN | Separate scoped upstream credential issued from Nyx Account and provided through Secret Manager. | Missing token prevents normal startup; revoked or invalid token prevents Janus reads. |
| PRAXIS_ACCESS_TOKEN | Legacy static bearer secret, used only in bearer mode for controlled testing. | Does not authorize calls in OAuth mode; do not enable a fallback. |
| PORT | HTTP listening port supplied by the runtime (default 8080). | Incorrect listener configuration can prevent Cloud Run startup or routing. |

Cloud Run terminates HTTPS. External invocation may be allowed at the platform layer so ChatGPT can reach the OAuth discovery endpoint; that is not permission to read nutrition. Praxis must still protect the application with its OAuth gate. Verify rejection of unauthorized requests before allowing external invocation. The runtime service account needs only the applicable secret access; GitHub deployment identity is a separate boundary.

## JWT validation and discovery

| Concept | Meaning in this implementation |
| --- | --- |
| JWKS | JSON Web Key Set published at the issuer's .well-known/jwks.json endpoint. Praxis fetches keys only from the configured issuer; kid selects an RSA key. Keys are cached for five minutes and an unknown kid triggers a refresh subject to a five-second cooldown. |
| iss / aud | Identify the trusted issuer and intended resource. Both are validated by golang-jwt/jwt/v5 against configured values. |
| sub / azp | Identify the authorized owner and OAuth client. Both are compared explicitly by the gate. |
| iat / exp | Issued-at and expiration time claims; required by the decoder alongside iss, aud and sub. |
| scope / gty | Required nutrition:read scope and rejection of the client-credentials grant. |
| Protected resource metadata | Public GET /.well-known/oauth-protected-resource/mcp (also the generic metadata path) advertises resource, issuer, scope and header bearer method. |
| WWW-Authenticate | A missing or rejected token receives HTTP 401 with a Bearer challenge pointing to the metadata URL; this helps the client discover how to authorize. |

JWT contents can be decoded without verification. Never trust a decoded claim until signature and claim checks succeed. Bearer tokens must be kept secret even though their payload is readable. The OAuth gate rejects malformed tokens, oversized tokens and invalid signatures and adds no-store response headers.

## Rebuild and verify

- Configure the custom Auth0 API, permission and user-delegated client above; copy the actual connector callback and match token endpoint authentication.
- Generate the upstream nutrition token in Nyx Account and provision it via Secret Manager with the Praxis runtime identity's access.
- Set the OAuth environment variables and deploy the service. Check the actual deployment configuration privately.
- Verify discovery returns the expected resource and issuer; unauthenticated tool access returns 401.
- In ChatGPT create or reconnect the custom MCP integration using OAuth, the exact MCP HTTPS URL and the matching Auth0 client configuration. Authorize the intended owner.
- Test all three nutrition tools with authorized access, then verify wrong issuer, audience, subject, client, scope, expired token, invalid signature and legacy bearer token are rejected. Use synthetic fixtures for negative tests.
- Run the Praxis unit suite locally with `go test -race ./...`. The existing OAuth tests cover discovery, successful synthetic authorization, several invalid claims, wrong signing key, malformed token and missing owner configuration. These tests are not evidence of live Auth0 settings.

## Troubleshooting

| Symptom | Check first |
| --- | --- |
| Login fails or redirect mismatch | Actual callback URL, allowed connection, client registration. |
| Code exchange fails / invalid_client | Client ID, secret where required, token endpoint authentication method. |
| Code exchange fails / invalid_grant | Code expiration, one-time use, redirect consistency and PKCE verifier. |
| Login succeeds but MCP returns 401 | Access token rather than ID token; issuer, audience, subject, azp, scope, expiration and key validity. Do not paste live tokens into public decoders. |
| Discovery fails | Exact HTTPS MCP URL, metadata route, configured resource, Cloud Run reachability. |
| Authorized tool call fails upstream | Janus URL, scoped token validity, secret access and Janus availability. Do not weaken OAuth to fix upstream failures. |

## References

- [Praxis OAuth gate](https://github.com/DonalGeraghty/praxis-mcp/blob/a48007ca73dcda3ced54705ba12a68bdae5ab7ed/auth.go)
- [Praxis server](https://github.com/DonalGeraghty/praxis-mcp/blob/a48007ca73dcda3ced54705ba12a68bdae5ab7ed/server.go)
- [OAuth tests](https://github.com/DonalGeraghty/praxis-mcp/blob/a48007ca73dcda3ced54705ba12a68bdae5ab7ed/auth_test.go)
- [Existing security boundaries](../security/authentication.md)
- [OAuth authorization code and PKCE](https://www.rfc-editor.org/rfc/rfc7636), [JWT](https://www.rfc-editor.org/rfc/rfc7519), [resource indicators](https://www.rfc-editor.org/rfc/rfc8707), [protected resource metadata](https://www.rfc-editor.org/rfc/rfc9728)

Exact dashboard values, callback URLs, credentials and personal identifiers are intentionally excluded. Client-side settings and troubleshooting explanations are general protocol guidance, not independently verified tenant configuration.
