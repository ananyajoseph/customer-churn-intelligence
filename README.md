# Customer Churn Intelligence

Customer churn prediction, model explainability, and an exploratory retention strategy using the Telco Customer Churn dataset.

[Open the Kaggle notebook](https://www.kaggle.com/code/ananyajoseph/customer-churn-intelligence)

[View the exported notebook](notebooks/customer_churn_intelligence.ipynb)

## Business question

Which customers receive higher churn scores, what contributes to those predictions, and what tradeoffs arise when prioritizing limited retention capacity?

## Data and approach

- 7,043 customers, 21 original columns, and 26.54% observed churn.
- [Dataset: Telco Customer Churn by blastchar](https://www.kaggle.com/datasets/blastchar/telco-customer-churn). Obtain the data from its source and review its terms before reuse.
- Converted `TotalCharges` to numeric. Eleven blank values belonged to zero-tenure customers; filling them with zero is a documented assumption.
- Stratified 80/20 split: 5,634 development and 1,409 held-out customers, seed 42.
- Training-fold preprocessing pipelines: numeric imputation/scaling and categorical imputation/one-hot encoding.
- Logistic Regression, Random Forest, and XGBoost compared using the same five stratified development folds.
- Out-of-fold threshold, calibration, and segmentation analysis; native XGBoost Tree SHAP explanations.

## Results

Development cross-validation means (classification metrics use threshold 0.50):

| Model | Precision | Recall | F1 | ROC-AUC | Average precision |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 0.6521 | 0.5438 | 0.5924 | 0.8461 | 0.6615 |
| Random Forest | 0.6750 | 0.5064 | 0.5783 | 0.8461 | 0.6607 |
| XGBoost | 0.6707 | 0.5331 | 0.5938 | 0.8472 | 0.6685 |

XGBoost led slightly on development average precision. The differences do not establish statistically reliable superiority.

Fixed XGBoost held-out evaluation: **ROC-AUC 0.8443**, **average precision 0.6579**, **Brier score 0.1359**, and **log loss 0.4180**.

| Fixed threshold | Precision | Recall | F1 | Customers flagged | False positives | Missed churners |
|---|---:|---:|---:|---:|---:|---:|
| 0.50 | 65.88% | 52.14% | 0.5821 | 296 | 101 | 179 |
| Development-selected F1 threshold: 0.3174894452095032 | 53.38% | 73.80% | 0.6195 | 517 | 241 | 98 |

The lower threshold identified 81 additional churners with 140 additional false alarms. It is a statistical scenario, not a profit-optimal policy.

## Explainability and segmentation

Contract, tenure, internet service, monthly charges, and online security had the largest average grouped Tree SHAP contributions across a seeded sample of 500 development customers. Contributions were verified to reconstruct model outputs. They explain predictions, not causal effects.

Provisional XGBoost OOF score bands:

| Band | Rule | Development customers | Observed churn |
|---|---|---:|---:|
| Low | score < 0.20 | 2,988 | 7.23% |
| Medium | 0.20 <= score < 0.50 | 1,457 | 33.08% |
| High | score >= 0.50 | 1,189 | 67.03% |

High contains 21.10% of development customers and 53.31% of observed churners. Low still contains 216 churners. Boundaries remain exploratory.

## Retention proposal

Investigate onboarding, billing, and service needs, then evaluate a suitable intervention through a prospective randomized pilot. Illustrative top-score contact limits of 10%, 20%, and 30% captured 28.70%, 51.24%, and 67.02% of historical development churners. These are alternative workload scenarios, not estimated customers saved. No outreach was performed.

## Reproduce

1. Open the Kaggle notebook and attach the source dataset.
2. Confirm its CSV path matches the path in the loading cell.
3. Restart the kernel, clear outputs, and run every cell in order.
4. Confirm the final `REPRODUCIBILITY_CHECK_PASSED` output.

The notebook was successfully rerun from a clean kernel in Kaggle. Reported versions: scikit-learn 1.6.1 and XGBoost 3.2.0. Other dependencies include Python, NumPy, pandas, Matplotlib, and SciPy; their exact versions were not recorded in this documentation. Results may vary across software versions. XGBoost's built-in Tree SHAP implementation avoids requiring the separate `shap` package.

The local package includes the exported notebook with executed outputs (92 cells, 52 code cells), documentation, and a dependency list. No dataset or fitted model is bundled. The export contains the successful final consistency-check output and no saved error outputs. See [REPRODUCIBILITY.md](REPRODUCIBILITY.md) for verification and local setup.

## Limitations

- Full-data EDA and the earlier Logistic Regression evaluation exposed information about the holdout. The final report is a held-out modeling evaluation, not pristine independent confirmation.
- Reused development folds informed model and threshold exploration; selected estimates can be optimistic.
- Static data does not establish feature availability at a future prediction date, prospective performance, or a future churn window.
- Group calibration diagnostics do not guarantee individual probability accuracy.
- SHAP, subgroup rates, and prediction scores do not establish intervention effects. Customer value, campaign costs, and effectiveness are not measured; no savings are claimed.
- Fresh prospective data and controlled intervention evidence are needed before operational use.

## Documentation

- [Executive summary](docs/EXECUTIVE_SUMMARY.md)
- [Model card](docs/MODEL_CARD.md)
- [Reproducibility and export workflow](REPRODUCIBILITY.md)

Prepared as a portfolio analysis. No repository license is assigned here; dataset terms remain separate.
