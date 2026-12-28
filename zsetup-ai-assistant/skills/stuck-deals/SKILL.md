---
name: stuck-deals
description: "Find Zoho CRM deals stuck in a stage or identify when and by whom a stage was entered."
---

# Find stalled deals

1. Resolve open stage values per pipeline with `search_pipelines` if unknown. Name the threshold in calendar days. If none was given, rank by age.
2. DealHistory requires an enabled and authorized Get Timeline or Get Related Records reader. In one `analyze_records` call, use Deals as d (open deals, name, owner, stage, closing date) and DealHistory as h (Potential_Name, Stage, Modified_Time, Modified_By, Moved_To__s). For current stages, narrow history to Moved_To__s is_null. The SQL below is for current stages only. For past moves, include completed stages and join on deal ID alone, filtering h.Stage for the stage entered.

```sql
SELECT d.id, d.Deal_Name, d.Owner, d.Stage, d.Closing_Date, d.record_url,
       h.Modified_Time AS entered, h.Modified_By AS moved_by,
       julianday(today()) - julianday(date(h.Modified_Time)) AS days
FROM d LEFT JOIN h ON h.Potential_Name__id = d.id
  AND h.Stage = d.Stage AND h.Moved_To__s IS NULL
ORDER BY days DESC, d.id
```

3. Apply any threshold in SQL before counting distinct deal IDs. Report unknown or conflicting histories separately. Check `complete` and link the oldest deals. If `rows_shown` is below `row_count`, label the list a preview. If history is unavailable, explain the gap. Deal edits and Last_Activity_Time cannot date a stage change.
