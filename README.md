# RAM-Price-Prediction-Using-Machine-Learning
Machine learning project for predicting RAM prices based on technical specifications and market-related factors using regression models.
# RAM Price Prediction Using Machine Learning

A machine learning regression project for predicting RAM prices based on technical specifications and market-related factors.

## Overview

RAM prices are influenced by various technical and market-related characteristics, including memory capacity, transfer speed, generation, latency, market segment, inventory availability, manufacturing utilization, and trends in high-bandwidth memory (HBM).

This project explores whether these characteristics can be used to accurately predict RAM prices in USD.

The project uses a dataset containing 10,000 RAM observations with 28 features covering product specifications and market conditions.

The main prediction target is:

- `price_usd` — RAM price in US dollars.

## Objectives

The main objectives of this project are:

1. Analyze the characteristics of the RAM pricing dataset.
2. Identify technical and market-related factors associated with RAM prices.
3. Develop machine learning regression models for RAM price prediction.
4. Compare the performance of multiple regression algorithms.
5. Optimize the best-performing model using hyperparameter tuning.
6. Evaluate model performance using appropriate regression metrics.
7. Interpret the model using feature importance and SHAP analysis.

## Dataset

The dataset contains 10,000 observations and 28 variables. or you can get data on: https://www.kaggle.com/datasets/moaz1911/ultimate-memory-crisis-hardware-market-dynamics

### Main Feature Categories

#### Product Characteristics

- `brand`
- `model_name`
- `generation`
- `form_factor`
- `capacity_gb`
- `module_count`
- `is_ecc`
- `speed_mts`
- `cas_latency`
- `voltage`
- `timing_string`
- `die_manufacturer`
- `die_type`
- `true_latency_ns`

#### Market and Industry Factors

- `region`
- `market_segment`
- `recommended_usage`
- `global_inventory_weeks`
- `fab_utilization_rate`
- `gpu_hbm_trend_gb`

#### Price-Related Variables

- `price_usd`
- `price_per_gb`
- `bandwidth_per_dollar`
- `latency_value_index`
- `speed_premium_ratio`
- `price_status`

The target variable for this project is:

```text
price_usd 

Machine Learning Approach

The project follows the following workflow:
Dataset
   │
   ▼
Data Understanding
   │
   ▼
Exploratory Data Analysis
   │
   ▼
Data Leakage Analysis
   │
   ▼
Feature Selection
   │
   ▼
Feature Engineering
   │
   ▼
Train-Test Split
   │
   ▼
Data Preprocessing
   │
   ▼
Regression Modeling
   ├── Linear Regression
   ├── Random Forest Regressor
   ├── Support Vector Regression
   └── XGBoost Regressor
   │
   ▼
Cross Validation
   │
   ▼
Hyperparameter Tuning
   │
   ▼
Model Evaluation
   │
   ▼
Feature Importance & SHAP
   │
   ▼
Final Model
