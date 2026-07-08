# House Price Prediction – MLDLC

Predicts median house values using the California Housing dataset (17,000 records, 9 features), 
following the complete Machine Learning Development Life Cycle.

## Approach
- EDA using Pandas, NumPy, and Seaborn (correlation heatmap, no missing values)
- Preprocessing: mean imputation, one-hot encoding
- Compared 4 models: Linear Regression, Polynomial Regression (degree 2), Ridge, Lasso

## Results
| Model | RMSE | R² |
|---|---|---|
| Linear Regression | 68,078 | 0.664 |
| **Polynomial Regression (degree 2)** | **61,934** | **0.722** |
| Ridge (α=1.0) | 68,078 | 0.664 |
| Lasso (α=0.1) | 68,078 | 0.664 |

Polynomial Regression performed best, reducing RMSE by ~9% over the linear baseline.

## Tools
Python, Pandas, NumPy, Seaborn, Scikit-learn, Matplotlib, Jupyter Notebook
