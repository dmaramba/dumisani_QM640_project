# South Africa Crime Pattern Forecasting

A quarterly analytics project for forecasting crime rates and identifying persistent hotspot patterns across South African provinces using SAPS crime statistics and Stats SA population estimates.

## Notebook

Primary notebook:
- SA_Crime_Analysis_Notebook.ipynb

This notebook covers the full end-to-end workflow from data quality checks to model benchmarking and final reporting outputs.

## Project Goal

Build a reproducible, decision-ready workflow that helps provincial planners:
- anticipate quarterly crime movements,
- monitor recurring hotspot provinces,
- compare forecasting approaches under a time-aware validation design.

## Data Sources

- SAPS crime statistics portal: https://www.saps.gov.za/services/crimestats.php
- Statistics South Africa: https://www.statssa.gov.za/

Core dataset used in the notebook:
- saps_crime_prepared_dataset.csv

Supporting data dictionary and cleaning summary:
-  saps_data_dictionary.csv
-  sa_crime_cleaning_summary.csv

## Notebook Workflow

The notebook is organized into 13 sections:

1. Data quality checks
2. Category selection for analysis
3. National trend analysis
4. Province hotspot ranking
5. Heatmap-ready pivot construction
6. Seasonal pattern analysis
7. Forecasting dataset preparation (lags and rolling features)
8. Baseline forecast model (Random Forest)
9. Export model-ready dataset
10. Final model benchmark (SARIMA, SARIMAX, Random Forest, XGBoost)
11. Hotspot classification metrics (Logistic Regression)
12. Interpretation of final results
13. Cell-by-cell result observations

## Models and Validation

Forecasting models:
- SARIMA
- SARIMAX
- Random Forest Regressor
- XGBoost Regressor

Classification model:
- Logistic Regression (balanced class weights)

Validation strategy:
- Chronological 80/20 holdout split by period
- Shared split across models for apples-to-apples comparison

## Key Exported Outputs

Generated CSV files:
- sa_crime_model_ready_dataset.csv
- model_comparison_final.csv
- hotspot_classification_metrics_final.csv

Generated figures:
- figures/fig1_trend_*.png
- figures/fig2_province_crime_rate.png
- figures/fig3_seasonality_*.png
- figures/fig4_feature_importance.png
- figures/fig5_model_comparison_rmse.png
- figures/fig6_confusion_matrix_heatmap.png

## Environment Setup

Recommended Python version:
- Python 3.11

Packages used in notebook:
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- statsmodels
- xgboost

Install with pip:

    pip install pandas numpy matplotlib seaborn scikit-learn statsmodels xgboost

## How to Run

1. Open SA_Crime_Analysis_Notebook.ipynb in Jupyter or VS Code.
2. Run cells in order from top to bottom.
3. Confirm output files are written in data analysis and figures.

## Notes on Interpretation

- Forecast outputs are suitable for quarterly risk ranking and planning support.
- Hotspot classification should be treated as a watchlist signal and reviewed with analyst oversight.
- For strict deployment use, keep leakage-safe validation controls in place and revalidate classification thresholds periodically.

## Author

Dumisani Maramba

QM640 V1 Data Analytics Capstone, Walsh College
