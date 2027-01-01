# Nyx

Reviewed 2027-01-01 against the [Nyx source](https://github.com/DonalGeraghty/nyx-ui/tree/9c3efde). Nyx is a React/Vite frontend served by nginx on Cloud Run. The browser calls Janus directly for accounts and application data.

Nyx provides nutrition diaries and charts, habit tracking and finance reports. Ask Nyx handles meal analysis and read-only finance questions. Account workspace preferences control the navigation. New accounts start with Nutrition enabled.

Nyx displays Janus's ledger classifications and totals. [Finance integration](../integrations/finance.md) describes the accounting contract. See [data ownership](../architecture/data.md#transient-meal-photos) for how meal photos are handled.

[Local setup and checks](https://github.com/DonalGeraghty/nyx-ui#run-locally) live in Nyx. [Release and runtime ownership](../infrastructure/cloud-deployment.md) is documented here.
