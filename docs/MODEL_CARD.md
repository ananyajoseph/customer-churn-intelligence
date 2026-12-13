# Model card: XGBoost portfolio candidate

## Purpose

Exploratory customer churn ranking and retention planning using a static Telco dataset. Not approved for production allocation or automatic customer actions.

## Inputs and target

Target: `ChurnFlag`, mapped from `Churn` (No=0, Yes=1). Predictors: 19 original customer attributes. Excluded: customer identifier, both target representations, and EDA-only tenure/charge bins. `SeniorCitizen` is treated as a categorical indicator. Original categories such as `No internet service` are preserved.

Zero-tenure missing total charges were filled with zero as a documented assumption. Pipeline imputation handles any remaining missing values; learned transformations are fitted within training folds.

## Configuration

XGBoost: 300 trees, depth 3, learning rate 0.05, subsample 0.8, column subsample 0.8, L2 regularization 1, binary logistic objective, histogram tree method, seed 42, two threads. No class weighting, resampling, or fitted probability recalibrator.

## Evaluation

Five stratified development folds, seed 42; fixed 80/20 stratified development/test split. Development mean average precision 0.6685. Held-out ROC-AUC 0.8443, average precision 0.6579, Brier 0.1359, log loss 0.4180.

Default classification cutoff 0.50 and development F1 scenario 0.3174894452095032 are reported without selecting a new rule from test results. Score bands below 0.20, 0.20 to below 0.50, and at least 0.50 are provisional.

## Explainability

Native Tree SHAP contributions use raw-margin/log-odds units and tree-path-dependent expectations. A seeded 500-row development sample was explained. Numerical checks verified additivity and probability reconstruction. Grouping dummy contributions can produce cancellation; global magnitude does not indicate a uniform direction or causal effect.

## Constraints

Historical EDA and baseline test exposure mean the holdout was not entirely untouched. Development selection can be optimistic. No formal superiority test, prospective validation, subgroup fairness audit, or intervention-effect study is provided. Predictions should not be interpreted as guaranteed individual risks or proof that an action prevents churn. Monitor data quality, feature availability, calibration, discrimination, and customer outcomes before any future deployment.
