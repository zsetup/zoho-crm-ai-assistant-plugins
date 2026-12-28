---
name: follow-up-list
description: "Prioritize overdue Zoho CRM tasks or open deals missing a recorded next step."
---

# Prioritize follow-ups

1. For overdue tasks alone, call `search_records` on Tasks with Status not_equal Completed and Due_Date less_than the user's local date. Filter “mine” by the connected owner ID. Sort earliest first and include What_Id and Who_Id. For a full list, pass each returned `next_page` as `page` with the same filters, sort and limit. If you stop early or coverage is incomplete, label it a preview.
2. For missed next steps, resolve open Deals stages with `search_pipelines` if needed. In one `analyze_records` use Deals, Tasks, Events and Calls, named d, t, e and c. Restrict d to open stages in table criteria. Include Next_Step on d and What_Id on each activity table. Apply this SQL filter to d. Each exclusion uses the deal link.

```sql
WHERE nullif(trim(d.Next_Step), '') IS NULL
  AND NOT EXISTS (SELECT 1 FROM t WHERE t.What_Id__id = d.id AND t.Status IS NOT 'Completed')
  AND NOT EXISTS (SELECT 1 FROM e WHERE e.What_Id__id = d.id AND e.Start_DateTime > now_local())
  AND NOT EXISTS (SELECT 1 FROM c WHERE c.What_Id__id = d.id AND c.Call_Start_Time > now_local())
```

3. Require complete activity coverage before claiming absence. Contact-only plans may be invisible. If analysis is unavailable, list open deals with blank Next_Step and flag unchecked activities. Rank by closing date and value within currency. Give owner, reason, proposed action and returned link. If `rows_shown` is below `row_count`, label the list a preview. A list request authorizes no writes or sends.
