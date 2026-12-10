# Project Progress Handoff

## Current status

- Task 1 is complete in `notebooks/marketing_insights.ipynb`, Sections 1-5. Its code cells were run with the project `.venv`, and the notebook JSON is valid.
- Task 2 (EDA) is complete in the same notebook, Sections 2.1-2.5. The analysis cells have saved outputs, and the final notebook section contains eight Key Insights with recommended actions.
- Next: Task 3 (Customer Segmentation). Update the final report template after Tasks 3-5 so it reflects the complete analysis.

## Task 1 results and decisions

- The sales table has 52,924 item rows. The merged analysis table preserves all 52,924 rows.
- Sales and marketing dates cover 2019. Customer, coupon month/category, tax category, and marketing date lookup keys are unique.
- Coupon discounts are stored as whole-number percentages; GST is stored as decimal rates. Only `Coupon_Status == "Used"` receives a matched coupon discount.
- Delivery charges repeat consistently within each transaction. They are allocated evenly across item rows, and the allocation reconciles to the original charge per transaction.
- Daily marketing spend repeats on the item-level merged table. Use the original daily marketing table for spend totals.
- The coupon schedule has no entries for `Backpacks`, `Fun`, `Google`, or `More Bags`. For 126 rows marked `Used` without a matching rate, the approved fallback is 0%; these rows are flagged with `Coupon_Rate_Unresolved`.
- All rows have `Invoice_Value`. The Task 1 total is $5,061,245.82 and includes the 0% fallback, which may overstate revenue.

## Task 2 results and decisions

- **Customers and retention:** First observed purchase in the 2019 data defines a new customer. Acquisition was highest in January (215) and lowest in November (68). Retention peaked at 27.5% in July, then fell to 14.7% in August and stayed near 15% through November. December retention is unavailable without January 2020 data.
- **Revenue and KPIs:** KPI tables cover month, ISO year-week, weekday, and category. December revenue was highest (about $539,472); June was lowest (about $339,444). Wednesday had the most orders (4,378), while Friday had the most revenue (about $939,074). Category customer counts can overlap across categories.
- **Coupon analysis:** Orders with at least one used-coupon item had $2.58M revenue across 12,258 orders (AOV about $210.68); orders without one had $2.48M across 12,803 orders (AOV about $193.61). These are descriptive comparisons, not proof of coupon impact. Unresolved-rate rows are retained and shown separately; the Task 2.2 sensitivity table presents 0%, 10%, 20%, and 30% assumptions.
- **Marketing and costs:** Marketing spend uses the original daily table. Total marketing spend was 34.3% of 2019 revenue; tax and delivery together were 13.9%. Monthly correlations with revenue were 0.853 for online spend and 0.775 for offline spend; there are only 12 monthly observations, and correlation does not establish causation.
- **Products:** The transaction-count and quantity top-ten lists overlapped by four SKUs. The Nest Learning Thermostat 3rd Gen-USA - Stainless Steel led by transaction count (3,511); Maze Pen led by quantity (16,234).
- The final Task 2 validation code was optional and removed; it is not required by the assignment. The required Key Insights summary remains in the notebook.

## Remaining notes

- Earlier purchase history outside 2019 is unavailable, so "new" means first observed in the dataset.
- Revenue, modeled tax, and cost shares may be affected by the 0% fallback for unresolved used-coupon rows.
- `reports/marketing_insights_summary.md` is the final-report template. Fill it in after Tasks 3-5 using verified notebook results; a separate report is optional if the notebook has a complete Markdown summary.
