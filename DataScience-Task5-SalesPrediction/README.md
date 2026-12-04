# Sales Prediction Using Python

**Oasis Infobyte SIP | Data Science Track | Task 5**

## Objective
Predict product sales from advertising spend on TV, Radio and Newspaper, and find which channel affects sales the most.

## Dataset
`Advertising.csv`: 200 markets, with TV, Radio and Newspaper ad budgets and Sales (no missing values).

## What the notebook covers
- EDA: null check, duplicates, descriptive statistics, pairplot
- Scatter plots: Sales vs TV, Radio and Newspaper
- Correlation heatmap
- 80/20 train/test split
- Models: Linear Regression (baseline), Polynomial Regression (degree 2), Random Forest
- Metrics: MAE, RMSE, R²
- Residual plot and actual-vs-predicted plot for the best model
- Channel impact via coefficients, standardised coefficients and feature importance

## Results
| Model | MAE | RMSE | R² |
|---|---|---|---|
| Linear Regression | 1.461 | 1.782 | 0.899 |
| Polynomial Regression (deg 2) | 0.526 | 0.643 | 0.987 |
| Random Forest | 0.629 | 0.758 | 0.982 |

**Best model:** Polynomial Regression (degree 2). **Most impactful channel:** TV, then Radio. Newspaper has almost no effect.

## How to run
```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook sales_prediction.ipynb
```

## Files
- `sales_prediction.ipynb`: full analysis with outputs
- `Advertising.csv`: dataset
- `README.md`: this file
