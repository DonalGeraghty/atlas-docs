# Finance and AI integration

Reviewed 2026-12-11. This captures the durable behavior from Janus's detailed pre-trim documentation; verify current source for changes.

## Read-only workbook access

Google Sheets is authoritative. Janus uses an approved binding to the exact account generation and workbook, with a dedicated reader identity impersonated using short-lived credentials scoped to spreadsheets.readonly. Sharing a workbook with the reader does not automatically authorize all Janus accounts.

Administrator setup lives in scripts/setup_sheets_reader.py and scripts/approve_finance_workbook.py. Use Application Default Credentials, grant Token Creator on the reader identity rather than project-wide, share only the intended workbook as Viewer, and approve the binding. Do not publish actual workbook IDs or emails.

## Reports and accounting

Sync imports combined data A:Q, validates headers and native cell values, and publishes one in-memory snapshot atomically. Finance values use Decimal and EUR strings; periods use Dublin calendar months. Each read is pinned to one snapshot and rule version. Failed sync retains the last valid snapshot where available; after restart sync_required is explicit.

Rules are validated data, not executable code. Priorities are deterministic; independent effects include accounting classification, category override and review flag. Duplicates/failed/reverted rows are excluded by code. Transfers and savings are not cash flow; principal is reported separately. Fees must not be subtracted twice. Sinking-fund recognition is stateful; unknown opening balance is provisional. Missing months and unknown values are never silently zeroed.

## AI provider access

Janus supports account-selected OpenAI, Anthropic and Mistral credentials protected by KMS. Finance Ask uses bounded provider-native tools against a pinned evidence snapshot, with server-side arithmetic and owner-scoped queries. No arbitrary SQL, network or write tools. Prompt/answer is not persisted by the finance agent according to the historical contract. Do not imply external providers have the same retention guarantees.

The historical implementation limits the agent to three tool rounds, six queries and one final answer; result byte limits, page limits and deadline are defined in source. Check current code before quoting exact limits.

Sources: [historical detailed Janus README](https://github.com/DonalGeraghty/janus-api/blob/1009b7bc9fba374c985716acc3f6d13e64e0d92a/README.md), [finance routes](https://github.com/DonalGeraghty/janus-api/tree/main/routes/finance), [finance core](https://github.com/DonalGeraghty/janus-api/tree/main/core/finance), [finance services](https://github.com/DonalGeraghty/janus-api/tree/main/services/finance).
