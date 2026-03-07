# Task 3: Linear Regression — Air New Zealand (AIR.NZ) Stock

**Course:** IA727001 – Artificial Intelligence & Data Science  
**Assessment:** Assignment 1 – Task 3  
**Student:** Roshan Aryal (1000123440)  
**Lecturer:** Dr. Mohsen Pashna  

---

## Overview

This project uses **multivariate linear regression** to predict the **Close** price of Air New Zealand (AIR.NZ) shares based on historical stock data.

> **Note:** The QUANDL API is no longer available, so we use `yfinance` (Yahoo Finance) instead. It provides the same columns (Open, High, Low, Close, Volume).

## What's Inside

| File | Description |
|------|-------------|
| `Air NZ Linear Regression.ipynb` | Main Jupyter Notebook with all 10 Actions |
| `open_vs_close.png` | Scatter plot — Open vs Close price |
| `correlation_heatmap.png` | Heatmap — Feature correlation matrix |

## Actions Covered

| # | Action | Description |
|---|--------|-------------|
| I | Data Analysis | Explore the dataset, identify features and target |
| II | Feature Separation | Split into X (features) and y (target) |
| III | Scatter Plot | Plot Open vs Close prices |
| IV | Correlation Analysis | Check correlations, discuss positive/negative |
| V | Train/Test Split | 70% training, 30% testing |
| VI | Model Training | Fit multivariate linear regression |
| VII | Coefficients | Report intercept (θ₀) and coefficients (θ₁–θ₄) |
| VIII | R² Score | Evaluate model on train and test data |
| IX | Predictions | Predict Close for 3 made-up feature sets |
| X | No Intercept | Re-run with `fit_intercept=False`, discuss results |

## Features Used

- **Features (X):** Open, High, Low, Volume
- **Target (y):** Close

## Visualizations

### Open vs Close Price
![Open vs Close](open_vs_close.png)

### Feature Correlation Heatmap
![Correlation Heatmap](correlation_heatmap.png)

## How to Run

1. Install dependencies:
   ```bash
   pip install yfinance pandas numpy matplotlib seaborn scikit-learn
   ```
2. Open `Air NZ Linear Regression.ipynb` in Jupyter Notebook or VS Code
3. Run all cells

## Key Results

- Open, High, and Low have **very strong positive correlation** with Close (near +1.0)
- Model achieves **R² ≈ 1.0** on both training and testing data
- No overfitting — model generalises well
- Intercept is naturally close to zero for price-based features
