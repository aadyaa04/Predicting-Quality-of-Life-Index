# Predicting Quality of Life Index

A reproducible cross-country data analysis and regression project using annual Quality of Life indicators published by Numbeo. The project reconstructs a country-year dataset for 2016–2025, examines its structure, and evaluates how well component indices reproduce the reported Quality of Life Index.

> **Research scope:** This is a component-based reconstruction exercise. The component indices are closely related to the construction of the composite Quality of Life Index; the models should not be interpreted as identifying causal effects or independently forecasting broader human well-being.

## Research questions

- How do the reported Quality of Life Index and its component indices vary across countries and years?
- How well can the composite index be reconstructed from its component indices?
- Which components contribute most to model predictions?
- How sensitive are the results to an unusual zero-target observation?

## Data

The reconstructed dataset contains **752 country-year observations**, **91 unique countries**, and **10 years (2016–2025)**. It includes the reported Quality of Life Index and eight component indices:

- Purchasing Power
- Safety
- Health Care
- Cost of Living
- Property Price-to-Income Ratio
- Traffic Commute Time
- Pollution
- Climate

The annual country-ranking pages on [Numbeo](https://www.numbeo.com/quality-of-life/rankings_by_country.jsp) were used as the public data source. The raw reconstructed file is in `data/numbeo_qol_2016_2025_reconstructed.csv`. See [data/README.md](data/README.md) for source and data notes.

## Workflow

1. **Data collection and reconstruction:** retrieve annual country-ranking tables and combine them into a country-year dataset.
2. **Exploratory analysis:** inspect distributions, missingness, outliers, correlations, and year-wise patterns.
3. **Modelling sample preparation:** preserve the raw data, identify the zero-target observation, and create a chronological split.
4. **Model comparison:** fit Linear Regression, Random Forest, and XGBoost using the eight component indices.
5. **Diagnostics and explainability:** examine coefficients, VIF, residuals, sensitivity to the zero-target row, permutation importance, and SHAP values.
6. **Prediction error analysis:** compare signed and absolute errors across models, inspect country-level deviations, and summarise Linear Regression errors across observed QoL quartiles.

## Repository structure

```text
Predicting-Quality-of-Life-Index/
├── data/
│   ├── README.md
│   └── numbeo_qol_2016_2025_reconstructed.csv
├── notebooks/
│   ├── 01_data_collection.ipynb
│   ├── 02_reconstruct_numbeo_dataset.ipynb
│   ├── 03_exploratory_data_analysis.ipynb
│   ├── 04_modelling_dataset_preparation.ipynb
│   ├── 05_model_training_and_evaluation.ipynb
│   └── 06_diagnostics_robustness_and_explainability.ipynb
└── outputs/
    ├── README.md
    ├── model_outputs/
    │   ├── model_comparison_2025.csv
    │   └── 2025_test_predictions.csv
    └── diagnostic_outputs/
        ├── linear_regression_coefficients.csv
        ├── predictor_vif.csv
        ├── zero_target_sensitivity.csv
        ├── permutation_importance.csv
        └── xgboost_shap_importance.csv
```

## Modelling design

The raw dataset has 752 rows. One observation (Venezuela, 2017) has a reported Quality of Life Index of 0.0 while its component values are non-zero. It is retained in the raw dataset but excluded from the primary modelling sample; a sensitivity run includes it.

- Primary modelling sample: **751 observations**
- Predictors: eight component indices
- Target: Quality of Life Index
- Training period: **2016–2024** (663 observations)
- Test period: **2025** (88 observations)

This chronological split tests performance on a later year. Countries can appear in both training and test periods, so it does **not** measure generalisation to entirely unseen countries.

## Results

### 2025 holdout performance

| Model | R² | MAE | RMSE |
|---|---:|---:|---:|
| Linear Regression | **0.9977** | **1.7063** | **1.8719** |
| XGBoost | 0.9816 | 3.5880 | 5.2734 |
| Random Forest | 0.9515 | 6.1326 | 8.5583 |

Linear Regression achieved the lowest errors on this 2025 holdout. The very high R² is consistent with reconstructing a composite index from its own related component indices; it should not be presented as evidence of causal relationships or as a standalone forecast of quality of life.

### Diagnostics and sensitivity

- **Multicollinearity:** predictor VIF values ranged from **1.311 to 3.608** (maximum for Purchasing Power). These values do not indicate severe multicollinearity in this specification.
- **Zero-target sensitivity:** including the Venezuela 2017 observation in training changed 2025 Linear Regression performance from R² **0.9977**, MAE **1.7063**, RMSE **1.8719** to R² **0.9897**, MAE **3.4458**, RMSE **3.9488**. The raw observation remains preserved.
- **Residuals:** the reported mean residual (actual minus predicted) is **−1.6949**, indicating an overall tendency toward overprediction on the test set. This bias should be considered alongside the low MAE/RMSE.
- **Permutation importance:** Purchasing Power and Pollution had the largest values (18.6398 and 13.7873 respectively).
- **Mean absolute SHAP:** Pollution (15.0476) and Purchasing Power (12.6466) were the largest contributors to XGBoost predictions.

The Linear Regression standardized coefficients were positive for Purchasing Power (+0.3969), Safety (+0.1903), Health Care (+0.1114), and Climate (+0.1922), and negative for Property Price-to-Income Ratio (−0.2020), Pollution (−0.3949), Traffic Commute Time (−0.1148), and Cost of Living (−0.0793). These are model associations conditional on the included predictors, not causal effects.


## Results and downloadable outputs

The model comparison table and country-level 2025 predictions are available in [outputs/model_outputs/](outputs/model_outputs/). Diagnostic exports—including coefficient estimates, VIF, sensitivity results, permutation importance, SHAP summaries, model-wise prediction error metrics, and error summaries by QoL quartile—are available in [outputs/diagnostic_outputs/](outputs/diagnostic_outputs/). A file-by-file guide is provided in [outputs/README.md](outputs/README.md).

## Interpretation and limitations

1. The target is a composite index and the predictors are its component indices. High predictive performance is therefore partly expected by construction.
2. The analysis is observational and does not establish that changing any one component causes a change in quality of life.
3. The 2025 holdout is a later-year split, not an unseen-country test; repeated countries occur across years.
4. Numbeo notes that its Quality of Life Index methodology has changed over time. Comparability across years should therefore be interpreted cautiously.
5. The zero-target observation is unusual relative to its non-zero components. It is excluded from the primary model but retained and tested in sensitivity analysis.
6. The negative mean residual indicates some systematic overprediction despite strong aggregate metrics.

## Reproducibility

Open the notebooks in order in Google Colab or Jupyter. The data reconstruction notebook documents collection; subsequent notebooks perform EDA, sample preparation, model comparison, and diagnostics. Install any missing notebook dependencies in the runtime before execution. The diagnostic CSV outputs are generated by Notebook 06 in the runtime's `diagnostic_outputs/` folder.

## Data and source acknowledgement

Data are reconstructed from publicly accessible annual country-ranking tables on [Numbeo](https://www.numbeo.com/quality-of-life/rankings_by_country.jsp). This repository is an independent analysis of those published data; it is not an official Numbeo publication or endorsement.
