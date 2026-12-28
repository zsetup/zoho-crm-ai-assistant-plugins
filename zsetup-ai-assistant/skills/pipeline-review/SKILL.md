---
name: pipeline-review
description: "Review open Zoho CRM pipeline by stage, seller or closing period, with deal counts and value."
---

# Review the pipeline

1. Use the connected user's dates and owner ID for “my”. Reuse known stage mappings or call `search_pipelines` for the relevant layout. Use the open stages' stored values. Separate unmapped stages when the forecast type is unclear. Use `search_fields` for uncertain fields or currencies.
2. Call `aggregate_records` on Deals with the scope in criteria. Group by Stage and requested dimensions, separating currencies. Request `[{"fn":"COUNT"},{"fn":"COUNT","field":"Amount"},{"fn":"SUM","field":"Amount"}]` to distinguish missing amounts from zero. Follow `next_offset` while more groups remain. Never total a page of deals.
3. Lead with the largest exposure, then show stage, deal count, value, missing amounts and coverage. If action is needed, use filtered `search_records` for leading exceptions with owner and closing date. Label these as a preview or follow each `next_page` for the full list. Copy returned `record_url` links only.

Current stages describe today's pipeline. Historical balances require dated evidence of earlier stages and amounts.
