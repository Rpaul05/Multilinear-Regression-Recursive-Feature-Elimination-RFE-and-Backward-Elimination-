# Multilinear Regression (RFE and Backward Elimination)

Predicting house prices with a multiple linear regression that is small enough to write out as an equation. Recursive Feature Elimination (RFE) shortlists the features, and backward elimination on p-values and VIF removes the ones that are not statistically justified.

## Results

| Model | Features | Test R² | MAE | RMSE |
|---|---|---|---|---|
| All features | 13 | 0.646 | 920,393 | 1,234,107 |
| RFE only | 12 | 0.648 | 913,327 | 1,230,808 |
| **RFE + backward elimination** | **10** | **0.643** | **924,224** | **1,240,461** |

The final model uses three fewer features with almost no loss in accuracy.

- **Biggest effects:** an extra bathroom (+1.14M), air conditioning (+0.71M) and a preferred area (+0.53M).
- **Typical error:** about 21% on unseen homes.
- **Known weakness:** error grows with price, and luxury homes are underestimated. `hotwaterheating` is no longer significant once robust standard errors are used.

![Actual vs predicted](images/actual_vs_predicted.png)
![Coefficients](images/coefficients.png)

## Workflow

1. **EDA** – price distribution, correlations, amenity premiums
2. **Train/test split** – 70/30, before any scaling
3. **Feature engineering** – binary encoding, dummy variables, min-max scaling fitted on training data
4. **Training** – full OLS baseline
5. **Tuning** – number of RFE features chosen by 10-fold cross-validation, then backward elimination
6. **Evaluation** – residual diagnostics and test-set metrics
7. **Deployment** – explicit equation and a `calculate_price()` function

## Run it

```bash
pip install -r requirements.txt
jupyter notebook notebooks/housing_price_regression.ipynb
```

## Structure

```
data/Housing.csv      545 homes, 12 features and price
notebooks/            the full analysis, with outputs
images/               figures used in this README
```

**Tech stack:** Python, pandas, NumPy, Matplotlib, seaborn, statsmodels, scikit-learn
