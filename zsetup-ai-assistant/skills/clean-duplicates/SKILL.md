---
name: clean-duplicates
description: "Find likely duplicate Zoho CRM contacts or leads, compare conflicts and plan safe cleanup."
---

# Review duplicate candidates

1. Verify uncertain fields with `search_fields`. In `analyze_records` select the relevant module and fields including Full_Name, with `match:["Email","Phone","Mobile"]` for any shared key. If names must also match, use `["Email+Full_Name","Phone+Full_Name","Mobile+Full_Name"]` instead of filtering completed groups. State the Leads conversion scope.
2. Return one row per record with `match_group IS NOT NULL`, ordered by group, including ID, name, match_on and record_url. Use `duplicates` for group and record counts. Flag chains, switchboards and placeholder addresses. If analysis is unavailable, `search_duplicates` requires all chosen fields to match and scans up to 2,000 rows. Check `complete` and disclose incomplete scans. If `rows_shown` is below `row_count`, label the list a preview. A group may span the cutoff.
3. Compare exact candidates with `get_records`. Show the proposed survivor, conflicts and related history at risk. With explicit authorization, use `update_records` to fill blanks or apply user-selected values. Check results before any further change. On uncertainty read back the IDs, never replay.

Matching cannot establish identity. Use Zoho's merge UI to preserve related records. MCP cannot move notes or attachments. Never simulate a merge by deleting duplicates.
