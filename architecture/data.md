# Data ownership and storage

Reviewed 2026-12-11. Logical paths use placeholders, not actual account identifiers.

| Domain | Source of truth | Storage |
| --- | --- | --- |
| Accounts | Janus | Firestore user documents |
| Nutrition | Janus | users/{email}/nutrition_entries/{entry_id} |
| Habit definitions, labels, timezone | Janus | users/{email}/habits/state |
| Habit check-ins | Janus | users/{email}/habit_checkins/{habit_id}_{date} |
| Finance source transactions | User's approved workbook | Google Sheets |
| Finance entry/reconciliation rules | User-owned operating policy | Google Drive rules sheet and CSV |
| Finance connection metadata and legacy rule history | Janus | Account-owned Firestore data (history not used by reports) |
| Finance derived reports | Janus calculations | In-memory, per-account snapshot |
| AI provider credentials | Janus | KMS-encrypted account-owned records |
| External nutrition credential | Janus | Hash on account document |

Habit state previously used a legacy Aether collection. The owner reported deleting old state; [Janus PR 52](https://github.com/DonalGeraghty/janus-api/pull/52) changed the active path without migration or fallback. Existing check-ins are separate and were not deleted by the code change. Check for orphan records when deliberately resetting a test account.

Account-generation and deletion guards prevent stale account operations. Habit transactions read required documents before writing; deletion uses retryable batches. Configured Firestore failures fail closed in habit storage; the explicit local demo uses process memory.

Nutrition entries include recorded items, portions, calories, protein and an eating timestamp. Totals are estimates. External nutrition responses omit raw source messages. Dublin calendar days are converted into UTC bounds, including daylight saving.

Finance imports are read-only; a failed refresh retains the last valid snapshot where available, marked stale. Process restart may require sync. Missing coverage is not zero spending. No cache is assumed durable or shared across instances.

Sources: [habit storage](https://github.com/DonalGeraghty/janus-api/blob/main/services/firebase/habits.py), [nutrition storage](https://github.com/DonalGeraghty/janus-api/blob/main/services/firebase/nutrition.py), [external nutrition route](https://github.com/DonalGeraghty/janus-api/blob/main/routes/external_llm_nutrition.py), [historical detailed Janus reference](https://github.com/DonalGeraghty/janus-api/blob/1009b7bc9fba374c985716acc3f6d13e64e0d92a/README.md).
