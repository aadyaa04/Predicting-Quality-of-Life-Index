# Model and diagnostic outputs

CSV files in this directory are exported from the project's modelling and diagnostic notebooks.

## Model outputs

- [2025 model comparison](model_outputs/model_comparison_2025.csv): R², MAE, and RMSE for the three regression models on the chronological holdout.
- [2025 test predictions](model_outputs/2025_test_predictions.csv): actual values and predictions for all 88 countries in the 2025 holdout.

## Diagnostic outputs

- [Linear Regression coefficients](diagnostic_outputs/linear_regression_coefficients.csv): raw and standardized coefficient estimates.
- [Predictor VIF](diagnostic_outputs/predictor_vif.csv): variance inflation factors.
- [Zero-target sensitivity](diagnostic_outputs/zero_target_sensitivity.csv): holdout performance with and without the Venezuela 2017 zero-target observation in training.
- [Permutation importance](diagnostic_outputs/permutation_importance.csv): change in model score after feature permutation.
- [XGBoost SHAP importance](diagnostic_outputs/xgboost_shap_importance.csv): mean absolute SHAP values.
- [Prediction error summary by model](diagnostic_outputs/prediction_error_summary_by_model.csv): MAE, median absolute error, RMSE, signed error, and under-/overprediction shares for the 2025 holdout.
- [Prediction errors by QoL quartile](diagnostic_outputs/prediction_errors_by_qol_quartile.csv): country counts and error summaries across four observed QoL groups.

Notebook 06 also exports a detailed country-level prediction error file for all three models. That file is generated in the Colab `diagnostic_outputs` folder.

The 2025 holdout predictions and metrics are reported as model outputs, not as evidence of causal relationships. The target is a composite index and the predictors are related component indices.