# Project Progress Handoff

## Current status

- Task 1 is complete in `notebooks/marketing_insights.ipynb`, Sections 1-5. Its code cells were run with the project `.venv`, and the notebook JSON is valid.
- Task 2 (EDA) is complete in the same notebook, Sections 2.1-2.5. The analysis cells have saved outputs, and the final notebook section contains eight Key Insights with recommended actions.
- Task 3 (Customer Segmentation) is complete in `notebooks/marketing_insights.ipynb`, Sections 3.1-3.6. The RFM and K-Means cells have saved outputs, and the RFM revenue totals reconcile to the Task 1 invoice total.
- Next: Task 4 (Customer Lifetime Value Classification). Update the final report template after Tasks 3-5 so it reflects the complete analysis.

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

## Task 3 results and decisions

- **Customer-level RFM:** Used 1 Jan 2020 as the reference date. The table has 1,468 customers, one row per `CustomerID`, with no missing customer IDs, duplicate customer rows, or missing RFM values. Frequency counts distinct transactions; Monetary sums item-row `Invoice_Value`.
- **Rule-based segments:** Scored each RFM metric from 1 to 4 using percentile ranks, reversing Recency. Ties retain equal scores, so score bands need not have exactly equal counts. Composite-score bands are Standard 3-5, Silver 6-7, Gold 8-9, and Premium 10-12. Their customer counts are 401, 337, 317, and 413 respectively. Average customer revenue rises from about $495 (Standard) to $7,918 (Premium); rounded revenue shares are approximately 4%, 10%, 22%, and 65%.
- **K-Means preparation:** Recency skewness was 0.45 and remained untransformed; Frequency (5.69) and Monetary (6.99) were log1p-transformed. All three features were standardized before clustering.
- **Cluster-count choice:** Compared k=2 through 10 using inertia and silhouette. k=2 had the highest silhouette (0.379); k=4 scored 0.362 and was selected as an elbow/actionability tradeoff. Keep k=4 if the profiles remain useful to marketing.
- **K-Means profiles:** Four clusters cover all 1,468 customers. Cluster 0 has 434 customers, recent activity and the highest average Monetary ($7,996), contributing 69% of revenue. Cluster 1 has 435 customers with average Monetary $1,421 and 12% of revenue. Cluster 2 has 372 customers, the highest average Recency (267 days), average Monetary $2,513, and 18% of revenue. Cluster 3 has 227 customers, average Frequency 1.85 and average Monetary $168, contributing about 1% of revenue.
- **Comparison and recommendation:** 88.9% of Premium customers fall in cluster 0; 53.6% of Standard customers fall in cluster 3. Silver is concentrated in clusters 1 and 2 (55.5% and 40.9%); Gold is spread across clusters 1, 2, and 0 (47.9%, 30.9%, and 21.1%). Use transparent RFM tiers as the primary marketing segmentation and K-Means profiles to refine offers and timing within tiers.
- Revenue profiles reconcile to the Task 1 total of $5,061,245.82. This total includes the documented 0% fallback for unresolved used-coupon rows and may overstate revenue.

## Remaining notes

- Earlier purchase history outside 2019 is unavailable, so "new" means first observed in the dataset.
- Revenue, modeled tax, and cost shares may be affected by the 0% fallback for unresolved used-coupon rows.
- `reports/marketing_insights_summary.md` is the final-report template. Fill it in after Tasks 3-5 using verified notebook results; a separate report is optional if the notebook has a complete Markdown summary.
