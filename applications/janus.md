# Janus API

Reviewed 2027-01-01 against the [Janus source](https://github.com/DonalGeraghty/janus-api/tree/aa0f99b). Janus is the shared Go REST backend. It owns account authentication, nutrition and habit records, finance calculations and provider access.

Janus stores account data in Firestore and uses Cloud KMS to protect per-user provider credentials. It reads the approved finance workbook through a dedicated impersonated identity. It provides Praxis with scoped nutrition access separate from regular account sessions. See [data ownership](../architecture/data.md), [finance](../integrations/finance.md) and [authentication](../security/authentication.md).

Use the [Janus README](https://github.com/DonalGeraghty/janus-api#run-locally) for the Go demo and tests. The repo also keeps the [API contract fixture](https://github.com/DonalGeraghty/janus-api/blob/main/internal/app/testdata/api_contract.json). See [Cloud Run releases](../infrastructure/cloud-deployment.md) for the production boundary.
