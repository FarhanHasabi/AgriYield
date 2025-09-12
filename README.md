# Project Description

This repository contains my solution for the AgriYield 2025 Kaggle Competition, which bring me into 11th position
.
The goal is to predict maize yield based on soil characteristics, climate/weather data, and satellite imagery features.
Accurate yield forecasts can assist farmers, policymakers, and planners in making better decisions about resource allocation, crop selection, and risk mitigation.

## Dataset

The competition provides:
| Data | Description |
| :----: | ----------- |
| train.csv | training data with yield values and features (soil, weather, satellite metrics).|
| test.csv |test data to predict yields.|
| sample_submission.csv | format for submission to Kaggle.|
| data_description.md | Additional descriptions of columns/features are available in the competition page.|

I also performed additional feature engineering on top of the provided features (see Methodology below).|\

## Methodology

My workflow to solve this competition:

### Data Preprocessing
  1. Handle missing values and outliers.
  2. Normalize/transform features if needed.
  3. Aggregate satellite and climate data over relevant periods.

### Exploratory Data Analysis (EDA)
1. Visualize target distribution and relationships with key features.

2. Study regional/temporal variations in yield.

3. Correlation heatmaps and scatterplots to identify potential strong predictors.

4. Feature Engineering

5. Create summary statistics (mean, max, min, variance) for weather data.

6. Encode categorical variables (e.g., soil types or regions).


### Model Selection & Training

1. Benchmark models: Linear Regression, Random Forest, Gradient Boosting (LightGBM/XGBoost/CatBoost).

2. Use cross-validation (e.g., K-fold or region/time-based splits) to evaluate performance.

3. Hyperparameter tuning using Grid/Random/Bayesian search.

### Ensembling / Stacking

1. Combine predictions from multiple models to improve performance and stability.

### Prediction & Submission

1. Generate predictions on test.csv.

2. Save them in the sample_submission.csv format for Kaggle upload.
