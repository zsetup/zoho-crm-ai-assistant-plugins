---
name: forecast-check
description: "Check a Zoho CRM sales forecast against won revenue, weighted pipeline and missing close data."
---

# Check the forecast

1. Confirm the reporting window in the user's time zone. Use `search_pipelines` for unknown stage and forecast mappings, `search_fields` for uncertain probability or currency fields. Separate open, won, lost and unmapped stages per pipeline. Never infer stage meaning from a percentage.
2. For a weighted forecast use one `analyze_records` on Deals. Group by currency and seller if requested. Within the closing window, return won value, open face value and open weighted value separately. For open deals use `SUM(CASE WHEN Probability BETWEEN 0 AND 100 THEN Amount * Probability / 100.0 END)`. Count missing or invalid inputs. Include overdue or undated open deals in separate exception buckets outside the period totals.
3. For simple unweighted sums use `aggregate_records`. Follow returned `next_offset` values for all aggregate groups. If analysis shows fewer rows than `row_count`, label the breakdown a preview. Compare with a supplied target on the same period and currency basis. Show the equation and coverage. Partial reads, absent targets and unavailable weights limit what can be concluded.

Label the result as an estimate from current records. Zoho targets, manager adjustments and historical submissions need their own evidence.
