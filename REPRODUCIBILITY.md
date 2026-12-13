# Reproducibility and notebook export

## Verified execution

The Kaggle notebook was restarted with outputs cleared, then executed from beginning to end. The final checks verified split sizes, fixed XGBoost metrics, segment totals, and SHAP reconstruction. The terminal notebook message was `REPRODUCIBILITY_CHECK_PASSED`.

This check establishes successful execution in the observed Kaggle environment, not reproducibility across every dependency version or future data source.

## Export included

The saved Kaggle draft was exported to `notebooks/customer_churn_intelligence.ipynb`. The 92-cell notebook includes 52 code cells, rendered outputs, the executive summary, and the successful final consistency-check output. Its size is approximately 1.5 MB. JSON structure and Python cell syntax were checked locally; no saved error outputs or common credential/session-URL patterns were found. Local execution has not been performed. Full `nbformat` schema validation was unavailable because that package was not installed in the local Python environment.

## Local setup

Create a virtual environment, install `requirements.txt`, and open the notebook with JupyterLab. The scikit-learn and XGBoost versions match the observed Kaggle run; other dependencies are unpinned because their original versions were not recorded. This is not a complete environment lockfile.

Download the dataset from its source and set the notebook's `file_path` to your CSV location. The first file-discovery cell uses `/kaggle/input` and may print nothing locally; it is not used to load the data. Restart the kernel and run all cells in order. Compare results with the documented tolerance checks.

## Refresh the export

1. In the Kaggle notebook, use **File > Download Notebook** after confirming the latest draft is saved.
2. Save the exported `.ipynb` under `notebooks/customer_churn_intelligence.ipynb` in this project.
3. Inspect the export for credentials, identifiers, bulky outputs, and any private content before publication. Do not include account session URLs or tokens.
4. Record exact Python and package versions from the runtime before creating a pinned local environment. Do not infer versions from this documentation.
5. Keep the dataset at its original source unless its terms permit redistribution. Document any local path changes in the loading cell.
6. For local execution, install the recorded dependencies, adapt only the dataset path, restart the kernel, and run all cells. Compare against documented results with appropriate numeric tolerance.

The project is published at https://github.com/ananyajoseph/customer-churn-intelligence. It contains no dataset, fitted model, API credential, or claimed local execution result. Before publication, review the repository license choice separately from dataset terms.

