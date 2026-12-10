# Project Progress Handoff

## Current status

- Task 1 is complete in `notebooks/marketing_insights.ipynb`, Sections 1-5. Its code cells were run with the project `.venv`, and the notebook JSON is valid.
- Task 2 (EDA) is complete in the same notebook, Sections 2.1-2.5. The analysis cells have saved outputs, and the final notebook section contains eight Key Insights with recommended actions.
- Task 3 (Customer Segmentation) is complete in `notebooks/marketing_insights.ipynb`, Sections 3.1-3.6. The RFM and K-Means cells have saved outputs, and the RFM revenue totals reconcile to the Task 1 invoice total.
- Task 4 (Customer Lifetime Value Classification) is complete in the same notebook, Sections 4.1-4.5. The notebook was rerun after adding a majority-class baseline to the model comparison.
- Task 5 (Next Purchase Day Classification) is complete in `notebooks/marketing_insights.ipynb`, Sections 5.1-5.6. The eligibility, target, feature-table, split, and model cells have saved outputs; model results and the campaign-timing recommendation are documented.
- Remaining: Update `reports/marketing_insights_summary.md` with verified Tasks 3-5 results, then run and inspect the full notebook from top to bottom.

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

## Task 4 results and decisions

- **Target and cohort:** Use January-August 2019 customer behavior to predict September-December 2019 revenue. This is a four-month value proxy, not true lifetime value. Include customers with at least one purchase by 1 September; customers without a later-period purchase have $0 target revenue. The resulting cohort has 1,129 unique customers, with no duplicate rows or missing gender/location after joining customer attributes.
- **Features and leakage controls:** Early-period features are distinct transaction frequency, category variety, days since last purchase at the 1 September cutoff, average order value, and the share of item rows marked `Used` for coupons, plus gender and location. `CustomerID` and target-period revenue are excluded from model predictors. The coupon rate is item-row weighted, not order weighted. Tenure was omitted because its measurement date was unspecified.
- **Value classes:** Low = $0 target-period revenue; among positive-revenue customers, Medium is at or below the positive-revenue median and High is above it. The median is $2,007.79. Class counts are Low 780 (69.1%), Medium 175 (15.5%), and High 174 (15.4%).
- **Split and preprocessing:** Stratified 75/25 split with `random_state=42`: 846 training and 283 test customers. Numeric values are median-imputed and standardized; gender and location are most-frequent-imputed and one-hot encoded. Preprocessing is fit on training data only, producing 12 model features. Both classifiers use balanced class weights.
- **Model comparison:** On the held-out test set, Logistic Regression scored 43.1% accuracy, 0.397 macro F1, and 0.464 weighted F1. Random Forest scored 64.7% accuracy, 0.488 macro F1, and 0.641 weighted F1. An always-Low baseline scored 68.9% accuracy, 0.272 macro F1, and 0.562 weighted F1. Random Forest improves macro and weighted F1 over the baseline, but not accuracy.
- **Per-class performance:** Random Forest precision/recall/F1 were 0.759/0.790/0.774 for Low, 0.333/0.318/0.326 for Medium, and 0.395/0.341/0.366 for High. Logistic Regression had higher Medium and High recall (0.523 and 0.500) but low precision (0.217 and 0.286), meaning more false positives. The minority-class results are weak and should be considered alongside the confusion matrices, not hidden by accuracy.
- **Feature interpretation and recommendation:** Random Forest's largest importances were Early Recency (0.213), Early Average Order Value (0.205), Early Coupon Use Rate (0.174), and Early Frequency (0.160). In Logistic Regression, category variety (0.225), average order value (0.179), and frequency (0.114) had the strongest positive coefficients for the High class. These are model associations, not causal effects. Use predictions only to prioritize exploratory campaign tests; do not treat the labels as reliable individual value judgments or automate high-value targeting from these results.
- **Limitations:** The model uses a single 2019 feature/target window and one stratified random holdout, so it has no validation on a later cohort. The four-month revenue target is affected by the unresolved used-coupon 0% fallback; this can affect both target revenue and early average-order-value features. The initial customer cohort excludes people whose first observed purchase was after August.

## Task 5 results and decisions

- **Eligibility:** From 1,468 customers with observed purchase dates, 734 had at least two distinct calendar purchase dates and qualified as repeat customers; 734 with one date were excluded. Multiple transactions on one date count as one purchase date.
- **Target and boundaries:** For each repeat customer, average the day gaps between consecutive distinct purchase dates. The documented non-overlapping classes are `(0, 30]`, `(30, 60]`, `(60, 90]`, and `>90` days; exactly 30, 60, or 90 days goes in the class ending at that boundary. The 734 average-gap targets have mean 64.93 days, median 50.79, and range 1-351 days.
- **Class balance:** 0-30 days: 237 (32.3%); 30-60 days: 184 (25.1%); 60-90 days: 131 (17.8%); 90+ days: 182 (24.8%).
- **Features and table checks:** Features are 2019 Recency as of 1 Jan 2020, distinct transaction frequency, Monetary, average order value, category variety, item-row-weighted coupon-use rate, gender, and location. Tenure is omitted because its measurement date is unspecified. The model table has 734 rows, 734 unique customers, no duplicate IDs, missing labels, or missing predictor values, and no gap-derived predictors. `CustomerID` is an identifier only.
- **Split and preprocessing:** Stratified 75/25 split with `random_state=42`: 550 training and 184 test customers. The test class counts are 59, 46, 33, and 46 in the four interval classes. Numeric features are median-imputed and standardized; categorical features are most-frequent-imputed and one-hot encoded within each model pipeline, fitted on training data only.
- **Model comparison:** On the held-out test set, Logistic Regression scored 42.4% accuracy, 0.404 macro F1, and 0.411 weighted F1. Random Forest scored 35.9%, 0.333, and 0.351. The majority-class baseline scored 32.1%, 0.121, and 0.156. Logistic Regression performed best overall; both trained models exceeded the baseline on accuracy and macro F1.
- **Per-class performance:** Logistic Regression precision/recall/F1 were 0.510/0.441/0.473 for 0-30 days, 0.370/0.217/0.274 for 30-60, 0.375/0.364/0.369 for 60-90, and 0.405/0.652/0.500 for 90+ days. Random Forest's corresponding F1 scores were 0.450, 0.241, 0.194, and 0.446. Confusion matrices are saved in the notebook.
- **Recommendation and limitations:** Use Logistic Regression only to inform exploratory reminder-timing tests with a control group; do not automate individual send dates. Features and labels both summarize 2019, so this is historical association, not a time-valid campaign forecast. The one-year window truncates some purchase histories, and results use one stratified random holdout; 60-90-day metrics are based on 33 test customers.

## Remaining notes

- Earlier purchase history outside 2019 is unavailable, so "new" means first observed in the dataset.
- Revenue, modeled tax, and cost shares may be affected by the 0% fallback for unresolved used-coupon rows.
- `reports/marketing_insights_summary.md` is the final-report template. Fill it in after Tasks 3-5 using verified notebook results; a separate report is optional if the notebook has a complete Markdown summary.
