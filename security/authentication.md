# Authentication and credential boundaries

Reviewed 2026-12-11.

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

Praxis validates RS256 signatures using issuer JWKS, issuer, audience, required time claims, subject, authorized party and scope; rejects client-credentials grants. The production design uses OAuth without static-token fallback. Discovery metadata is public; application calls require authorization even when Cloud Run allows external invocation.

Never broaden this single-owner gateway to other people without redesigning per-user upstream authorization. No AI client receives direct Firestore access.

## Secret handling

Keep actual credentials outside Git. Praxis reads the upstream token through Secret Manager. The Auth0 client secret is configured in the OAuth client, not Praxis. Janus stores provider keys encrypted by KMS and its current deployment supplies JWT and Web Push configuration through GitHub Actions secrets. Do not claim all secrets have been migrated to Secret Manager; moving Janus runtime secrets there is a possible future improvement.

Use placeholder values in examples. Avoid putting tokens in URLs, screenshots, logs or chat. For rotation: issue a replacement upstream credential, update Secret Manager, deploy a revision that picks it up and verify access; the old token is revoked immediately, so plan for brief interruption. If a credential is exposed, revoke it rather than merely removing the file from Git.

Sources: [Janus token route](https://github.com/DonalGeraghty/janus-api/blob/main/routes/external_llm_nutrition.py), [Praxis OAuth](https://github.com/DonalGeraghty/praxis-mcp/blob/main/oauth_gate.py), [Janus deployment](https://github.com/DonalGeraghty/janus-api/blob/main/.github/workflows/deploy.yml).
