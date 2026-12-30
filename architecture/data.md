# Data ownership and storage

Reviewed 2026-12-30. Logical paths use placeholders, not actual account identifiers.

| Domain | Source of truth | Storage |
| --- | --- | --- |
| Accounts | Janus | Firestore user documents (including workspace preferences) |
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

## Transient meal photos

The authenticated Janus nutrition analysis and conversation endpoints accept text and/or up to three JPEG or PNG images (2 MiB per decoded image, at most 2048 pixels per side, 9 MiB total request). Janus validates the image type and dimensions, re-encodes in memory as JPEG to strip metadata and forwards only the current turn's images to the account-selected verified vision-capable model. It does not persist/echo images or include them in subsequent conversation history. Image-only requests use a default analysis prompt; unsupported custom models are rejected. Only the reviewed structured meal can be saved through the existing entries endpoint. Provider data retention policies are separate; OpenAI requests set store: false.

Sources: [attachment validation](https://github.com/DonalGeraghty/janus-api/blob/a8a3cfa901239699afa9914563db7660120fef69/internal/app/meal_images.go), [AI handler](https://github.com/DonalGeraghty/janus-api/blob/a8a3cfa901239699afa9914563db7660120fef69/internal/app/ai.go), [image regression tests](https://github.com/DonalGeraghty/janus-api/blob/a8a3cfa901239699afa9914563db7660120fef69/internal/app/meal_images_test.go), [habit storage](https://github.com/DonalGeraghty/janus-api/blob/a8a3cfa901239699afa9914563db7660120fef69/internal/app/habits.go), [nutrition storage](https://github.com/DonalGeraghty/janus-api/blob/a8a3cfa901239699afa9914563db7660120fef69/internal/app/nutrition.go), [external nutrition route](https://github.com/DonalGeraghty/janus-api/blob/a8a3cfa901239699afa9914563db7660120fef69/internal/app/nutrition.go), [historical detailed Janus reference](https://github.com/DonalGeraghty/janus-api/blob/1009b7bc9fba374c985716acc3f6d13e64e0d92a/README.md).
