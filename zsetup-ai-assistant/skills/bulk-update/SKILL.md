---
name: bulk-update
description: "Preview, apply and verify a bulk Zoho CRM record update with a bounded selection and explicit authorization."
---

# Change records in bulk

1. Use `search_fields` to check editable fields, exact API names and picklists. Resolve users and lookups by ID. Use `search_records` with typed criteria and `count:true` for large selections. Negative comparisons include blanks. Add is_not_null if needed.
2. Read the matching IDs and current values with `search_records` or `get_records` for known IDs. Follow every returned `next_page` with unchanged criteria and limit. Exclude unchanged rows. Show count, filter, examples of old and new values, exclusions and automation effects. Stop on incomplete selection, ambiguity or preview-only requests. Obtain authorization for the exact change.
3. Recheck stale selections. Pass explicit string IDs to `update_records` in `records:[{id,fields}]` with only changed fields, up to 200 rows per module per call. Keep default triggers unless explicitly directed. Never expand a partial list to a broader filter.
4. Check each receipt. Use `get_records` with the changed fields for unresolved IDs, up to 100 per read. Report verified, failed, skipped and uncertain counts and identify exceptions. Stop on partial results or timeout. Never replay a batch blindly.

Zoho can apply only part of a batch. Correcting values cannot undo triggered email or other external effects.
