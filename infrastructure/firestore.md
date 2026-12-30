# Firestore database

Reviewed 2026-12-30. Janus uses the Google Cloud Go Firestore server SDK with Application Default Credentials. Production fails startup if Firestore initialization fails, and does not permit memory storage. Nyx and Praxis never connect directly to the database. Database location, edition, backup schedules, indexes and retention configuration are not independently verified; Cloud Run region does not establish database location.

## Physical layout

All paths below are illustrative and relative to the account document users/{email}. Actual identifiers and contents are private.

| Path | Purpose |
| --- | --- |
| users/{email} | Account record, generation and deletion state, external nutrition token hash and account settings |
| habits/state | Habit definitions, labels, timezone and schedules |
| habit_checkins/{habit_id}_{date} | Dated completion record |
| nutrition_entries/{entry_id} | Recorded food items, timestamp, calorie/protein totals |
| private/{provider} | Encrypted provider credentials |
| private/finance | Finance credential/connection metadata, including compatibility with older connections |
| finance_settings/{document} | Workbook approval and rule-set metadata |
| finance_rules/{rule_id} | Legacy validated accounting rules (retained for export/dry-run only) |
| finance_rule_history/{version} | Legacy rule version history; not used by ledger reports |
| push_subscriptions/{subscription_id} | Browser notification subscriptions |

Historical cleanup paths may still exist in code and are not active features. The legacy Aether state path was replaced by habits/state; do not recreate it or assume old check-ins were cleared.

## Access and integrity

Janus resolves account identity and checks generation/deletion state in relevant operations. Server SDK access is governed by IAM, so application-level ownership checks are essential; do not assume client Firestore rules protect server SDK calls. Habit writes are transactional and read necessary state before writes. Bounded documents and retryable deletion protect integrity. Account deletion must handle subcollections explicitly; deleting a parent document alone is not a complete deletion strategy.

External nutrition uses a hashed, revocable credential stored on the account; a token lookup resolves a single account and checks it again after reading. KMS-encrypted provider credentials are not plaintext data.

Nutrition day queries use Dublin midnight boundaries converted to UTC; history caps at 31 days and daily reads reject more than 500 entries. Finance source data remains in Google Sheets; the in-memory report snapshot is not a durable database or backup.

## Database operations

- Verify database location, Firestore mode, indexes and query requirements in the console; maintain required indexes when changing queries.
- Audit data access permissions and test account isolation, stale generation and account-deletion behavior.
- Review document reads/writes/deletes, storage and index usage as cost drivers. Check query patterns before adding broad history tools.
- Establish backup/export and restore procedures if required. Verify actual backup/PITR availability, schedule and retention before claiming coverage. Restores need isolated validation and may require separate storage or import workflows.
- Never export production records into the public repository. Use synthetic demo fixtures for development.
- For schema changes, explicitly choose migration, compatibility period or intentional reset. A rollback to old habit code can recreate the retired path.

See [logical data ownership](../architecture/data.md) and [cloud operations](cloud-operations.md).

Sources: [Firestore initialization](https://github.com/DonalGeraghty/janus-api/blob/a8a3cfa901239699afa9914563db7660120fef69/internal/app/run.go), [habit storage](https://github.com/DonalGeraghty/janus-api/blob/a8a3cfa901239699afa9914563db7660120fef69/internal/app/habits.go), [nutrition storage](https://github.com/DonalGeraghty/janus-api/blob/a8a3cfa901239699afa9914563db7660120fef69/internal/app/nutrition.go), [finance connections](https://github.com/DonalGeraghty/janus-api/blob/a8a3cfa901239699afa9914563db7660120fef69/internal/app/finance.go), [finance rules](https://github.com/DonalGeraghty/janus-api/blob/a8a3cfa901239699afa9914563db7660120fef69/internal/app/finance_rules.go), [push storage](https://github.com/DonalGeraghty/janus-api/blob/a8a3cfa901239699afa9914563db7660120fef69/internal/app/push.go), [provider credentials](https://github.com/DonalGeraghty/janus-api/blob/a8a3cfa901239699afa9914563db7660120fef69/internal/app/cloud.go).
