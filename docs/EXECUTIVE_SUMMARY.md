# Executive summary

The analysis examines 7,043 Telco customers, of whom 26.54% churned. It combines exploratory analysis, three classification models, threshold analysis, Tree SHAP, calibration diagnostics, and an exploratory retention proposal.

XGBoost achieved held-out ROC-AUC 0.8443 and average precision 0.6579. At threshold 0.50 it identified 52.14% of churners with 65.88% precision. A threshold selected on development data increased recall to 73.80% while reducing precision to 53.38%, illustrating the cost of broader coverage in false alarms and workload.

Contract and tenure contributed most strongly to the fitted XGBoost predictions in a sample of development customers. The provisional high-score group represented 21.10% of development customers and 53.31% of observed churners. These results support focused investigation of customer needs, not an automatic discount or contract-change campaign.

A prospective randomized pilot should measure whether a chosen intervention reduces future churn and creates incremental value. The current dataset does not measure intervention effectiveness, profit, or future-time generalization. Prior holdout exposure and repeated development analysis limit confirmation claims. No customers were contacted and no savings are asserted.
