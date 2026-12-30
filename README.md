# Marketing & E-Commerce Behavior Analysis

## Problem statement
Analyze campaign performance, e-commerce transactions, customer engagement and product performance using five original source tables. Prepared for TMP by Sohely Das.

## Findings (actual dataset)
- 2,000,000 events; 103,127 transaction records; 100,000 registered customers and 64,035 transacting customers.
- Recorded signed net revenue: 8,373,966.36 CU across 92,678 known revenue records. 10,449 rows lack revenue; total is therefore incomplete.
- Mean and median signed order revenue: 90.36 and 68.00 CU.
- Overall refund flag rate: 2.94%; highest recorded product-category revenue: Electronics.
- Leading attributed channel by known revenue: Affiliate; highest revenue month: 2022-12.
- Purchase share of events: 5.16%; highest observed device/source purchase share among groups with at least 1,000 events: tablet / Email.
- Discount/refund association Cramér's V = 0.0052; relative price/units Spearman rho = 0.0205. These descriptive associations do not establish causation.
- Revenue is already net of percentage discounts and signed for refunds. 100.00% agreement with catalogue formula among known rows; no double-discounting.
- 84.29% of session IDs span multiple customers. True sequential funnels cannot be reliably reconstructed. Campaign ROI and profit are unavailable because costs are absent; uplift comparisons are descriptive AOV proxies.

## Recommendations
1. Audit missing product/revenue records and enforce consistent session identifiers before making attribution decisions.
2. Investigate the leading attributed channel (Affiliate) and compare incremental conversion and cost through randomized holdouts, not raw revenue alone.
3. Review refund rates by category and discount level; test changes before rollout.
4. Use month-level demand and observed customer value cohorts for planning while validating pre-signup/pre-launch anomalies.
5. Capture marketing cost, product cost, consistent session journeys and experimental baselines for reliable ROI, margin and causal uplift.

## Reproduce
Open the notebook in Jupyter or Google Colab with the data/ folder. Install pandas, numpy, matplotlib, seaborn and scipy if required. The original events.csv is losslessly compressed as events.csv.gz for GitHub's 100 MB file limit; pandas reads it directly. The original customers(1).csv is included as customers.csv. Run all cells. Results and charts are written to results/ and visualizations/. Financial units are unspecified. 
