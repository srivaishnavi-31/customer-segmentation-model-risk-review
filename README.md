# customer-segmentation-model-risk-review
# AI Model Risk and Controls Review: Customer Segmentation Model

Independent self-review of a k-means customer segmentation model (k = 4, 2,237 customers).
Covers data governance, model stability, fairness, documentation, monitoring and governance controls,
using SR 11-7, NIST AI RMF 1.0 and India DPDP Act 2023 as yardsticks.

**Report:** [report/Customer_Segmentation_Model_Risk_Review.pdf](report/Customer_Segmentation_Model_Risk_Review.pdf)

## Key results
- 12 findings: 3 High, 7 Medium, 2 Low
- Segments unstable: mean ARI 0.61 across 20 re-runs
- Campaign-response finding is circular (campaign count is a model input)
- Personal data handling not documented

## Tools
Python (pandas, scikit-learn), Power BI, Excel

## Note
Self-review for portfolio purposes; the client is hypothetical.
