# Authentication and credential boundaries

Reviewed 2026-12-30.

| Credential | Used by | Boundary |
| --- | --- | --- |
| Janus session JWT | Nyx/browser | Normal account operations |
| Scoped nutrition token | Praxis → Janus | Read-only recorded nutrition |
| Auth0 OAuth access token | External client → Praxis | Single authorized owner and client, nutrition:read |
| AI provider credentials | Janus → provider | Account-selected provider; encrypted at rest |
| GitHub OIDC token | Deployment workflows | Short-lived federated cloud credentials |
| Runtime service identity | Cloud Run | Google resource access under IAM |
| Scheduler shared credential | Scheduled reminder request | Internal Web Push dispatch |

Janus creates one active nutrition token per account, returning the raw token at issuance and storing its SHA-256 hash on the account document. Rotation replaces the previous hash; revocation clears it. External reads resolve the account from the token, enforce account generation/deletion boundaries and recheck the token after reading. It is not a session JWT.

Praxis validates RS256 signatures using issuer JWKS, issuer, audience, required time claims, subject, authorized party and scope; rejects client-credentials grants. The production design uses OAuth without static-token fallback. Discovery metadata is public; application calls require authorization even when Cloud Run allows external invocation. The Go gate obtains RSA signing keys only from the configured issuer's JWKS endpoint, caches them for five minutes and refreshes on an unknown key with a five-second cooldown. Auth0 and the OAuth client handle refresh tokens, not Praxis.

Never broaden this single-owner gateway to other people without redesigning per-user upstream authorization. No AI client receives direct Firestore access.

## Secret handling

Keep actual credentials outside Git. Praxis reads the upstream token through Secret Manager. The Auth0 client secret is configured in the OAuth client, not Praxis. Janus stores provider keys encrypted by KMS. The Go deployment preserves existing JWT configuration when no Actions secret is supplied, bootstraps a random signing key for an existing service missing one, and updates optional Web Push settings only when supplied; see [runtime configuration](../infrastructure/cloud-deployment.md). Production fails startup without a JWT signing key. Do not claim all secrets have been migrated to Secret Manager; moving Janus runtime secrets there is a possible future improvement.

Use placeholder values in examples. Avoid putting tokens in URLs, screenshots, logs or chat. For rotation: issue a replacement upstream credential, update Secret Manager, deploy a revision that picks it up and verify access; the old token is revoked immediately, so plan for brief interruption. If a credential is exposed, revoke it rather than merely removing the file from Git.

Sources: [Janus token route](https://github.com/DonalGeraghty/janus-api/blob/a8a3cfa901239699afa9914563db7660120fef69/internal/app/nutrition.go), [Praxis OAuth](https://github.com/DonalGeraghty/praxis-mcp/blob/a48007ca73dcda3ced54705ba12a68bdae5ab7ed/auth.go), [Janus deployment](https://github.com/DonalGeraghty/janus-api/blob/main/.github/workflows/deploy.yml).
