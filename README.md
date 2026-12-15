# Predicting Quality of Life Index

A machine-learning project to study how economic, social, environmental, and institutional indicators relate to cross-country quality-of-life outcomes.

## Objectives

- Explore cross-country variation in quality-of-life indicators.
- Build and compare predictive models.
- Evaluate model performance using appropriate regression metrics.
- Interpret influential features and communicate the findings.

## Planned methodology

1. Identify a publicly accessible dataset and document its source and coverage.
2. Clean the data and conduct exploratory data analysis.
3. Establish a baseline regression model.
4. Compare tree-based models such as XGBoost with sequence models such as LSTM/GRU only if the data structure supports time-series modelling.
5. Evaluate using R², MAE, and RMSE.
6. Use SHAP or feature-importance methods to interpret model predictions.

## Repository structure

```text
Predicting-Quality-of-Life-Index/
├── data/          # Dataset documentation; raw data added only when permitted
├── notebooks/     # Exploration, modelling, and evaluation
├── src/           # Reusable code
├── outputs/       # Figures and evaluation results
└── README.md
```

## Current status

Project setup and research design. Dataset selection, implementation, and evaluation are pending. Results will be added only after the models have been run and evaluated in this repository.

## Reproducibility

The final version will document the dataset source, preprocessing decisions, train/test strategy, model settings, software requirements, and evaluation procedure.

## Related reading

A related project on this topic: [Predicting Quality of Life Index](https://github.com/johrioshi-0607/Predicting-Quality-of-Life-Index).
