# Finance and AI integration

Reviewed 2026-12-18. The ledger-only reporting contract is approved and proposed in application changes; verify merge/deployment before assuming it is live.

## Read-only workbook access

Google Sheets is authoritative. Janus uses an approved binding to the exact account generation and workbook, with a dedicated reader identity impersonated using short-lived credentials scoped to spreadsheets.readonly. Sharing a workbook with the reader does not automatically authorize all Janus accounts.

Administrator setup lives in scripts/setup_sheets_reader.py and scripts/approve_finance_workbook.py. Use Application Default Credentials, grant Token Creator on the reader identity rather than project-wide, share only the intended workbook as Viewer, and approve the binding. Do not publish actual workbook IDs or emails.

## Reports and accounting

Sync imports combined data A:Q, validates headers and native cell values, and publishes one in-memory snapshot atomically. Finance values use Decimal and EUR strings; periods use Dublin calendar months. Each read is pinned to one snapshot; legacy rule version metadata is fixed at zero. Failed sync retains the last valid snapshot where available; after restart sync_required is explicit.

The entry/reconciliation assistants (Dot and Finance Project) apply the user's rules before writing to the workbook. Janus performs no runtime reclassification, categorisation, note-based inference or sinking-fund allocation. It validates structural integrity and sums recorded signed amounts for Income, Expense and Refund rows marked YES; Transfer is always excluded from budget. A synthetic -€100 game purchase and +€50 refund in Games totals -€50. Nyx presents that category net in its waterfall drilldown.

A sinking-fund contribution is recorded as Expense/YES, its receiving leg as Transfer/NO and the previously funded bill as Expense/NO; any unfunded amount is recorded separately as Expense/YES. Releases of unused previously recognised funds are Refund/YES. Physical balances remain assets in the dated snapshot, not inferred from budget rows. Invalid fields and conflicting IDs are held for review; month-only records are included provisionally. Missing months and unknown values are never silently zeroed.

The original rules sheet, CSV and Janus Firestore rule history are retained. Historical rule management/dry-run endpoints are compatibility tools, not reporting inputs. Nyx removes the Rules tab. No ledger rewrite, cloud deletion or automatic deployment is part of this design change.

## AI provider access

Janus supports account-selected OpenAI, Anthropic and Mistral credentials protected by KMS. Finance Ask uses bounded provider-native tools against a pinned evidence snapshot, with server-side arithmetic and owner-scoped queries. No arbitrary SQL, network or write tools. Prompt/answer is not persisted by the finance agent according to the historical contract. Do not imply external providers have the same retention guarantees.

The historical implementation limits the agent to three tool rounds, six queries and one final answer; result byte limits, page limits and deadline are defined in source. Check current code before quoting exact limits.

Sources: [historical detailed Janus README](https://github.com/DonalGeraghty/janus-api/blob/1009b7bc9fba374c985716acc3f6d13e64e0d92a/README.md), [finance routes](https://github.com/DonalGeraghty/janus-api/tree/main/routes/finance), [finance core](https://github.com/DonalGeraghty/janus-api/tree/main/core/finance), [finance services](https://github.com/DonalGeraghty/janus-api/tree/main/services/finance).
