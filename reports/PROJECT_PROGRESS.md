# Project Progress Handoff

## Current status

- Task 1 is implemented in `notebooks/marketing_insights.ipynb`, Sections 1–5.
- Task 1 code cells were run in sequence with the project `.venv`; the notebook JSON is valid.
- Next: begin Task 2 (EDA). Complete the final summary only after all tasks and outputs are verified.

## Task 1 results and decisions

- The sales table has 52,924 item rows. The merged analysis table preserves all 52,924 rows.
- Sales and marketing dates cover 2019. Customer, coupon month/category, tax category, and marketing date lookup keys are unique.
- Coupon discounts are stored as whole-number percentages; GST is stored as decimal rates. Only `Coupon_Status == "Used"` receives a matched coupon discount.
- Delivery charges repeat consistently within each transaction. They are allocated evenly across item rows, and the allocation reconciles to the original charge per transaction.
- Daily marketing spend repeats on the item-level merged table. Use the original daily marketing table for marketing spend totals.
- The coupon schedule has no entries for `Backpacks`, `Fun`, `Google`, or `More Bags`. For 126 rows marked `Used` without a matching rate, the approved fallback is 0%; these rows are flagged with `Coupon_Rate_Unresolved`.
- All rows now have `Invoice_Value`. The Task 1 total is $5,061,245.82 and includes the 0% fallback, which may overstate revenue. Keep this caveat visible in later analysis.

## Remaining notes

- Section 1 has a minor display-text issue: a replacement character (`�`) appears in two labels; it does not affect the data or calculations.
- `reports/marketing_insights_summary.md` is a final-report template. Fill it in after Tasks 2–5 using verified notebook results; a separate report is optional if the notebook has a complete Markdown summary.
