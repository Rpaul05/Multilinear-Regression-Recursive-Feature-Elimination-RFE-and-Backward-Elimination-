# 🏡 House Price Prediction Using Multilinear Regression

A machine learning project that predicts house prices using **Multiple Linear Regression** with systematic feature selection and statistical analysis.

The project explores three regression approaches: a baseline model using all available features, Recursive Feature Elimination (RFE), and a refined model combining RFE with backward elimination. The objective is to build a simpler, interpretable regression model while maintaining reliable prediction performance.

## 📌 Project Overview

The dataset contains information about 545 residential properties, including their prices and various property characteristics.

The project uses feature selection techniques to identify the most relevant variables and reduce unnecessary model complexity.

### Models Implemented

- **Baseline Regression:** Multiple Linear Regression using all available features.
- **RFE:** Recursive Feature Elimination to identify important predictors.
- **RFE + Backward Elimination:** Further feature reduction using statistical significance (p-values) and Variance Inflation Factor (VIF).

## 📊 Model Performance

| Model | Number of Features | Test R² | MAE | RMSE |
|:---|:---:|---:|---:|---:|
| Full Feature Model | 13 | 0.646 | 920,393 | 1,234,107 |
| RFE Model | 12 | 0.648 | 913,327 | 1,230,808 |
| **Final Selected Model** | **10** | **0.643** | **924,224** | **1,240,461** |

The final model achieves a more compact structure by reducing the number of predictors from 13 to 10, with only a small change in predictive performance.

### Key Observations

- **Important Predictors:** Bathrooms, air conditioning, and preferred area show substantial positive associations with house prices.
- **Prediction Error:** The typical prediction error is approximately 21% on unseen properties.
- **Model Limitation:** Prediction errors increase for higher-priced properties, with luxury homes tending to be underestimated.
- **Statistical Significance:** The `hotwaterheating` variable becomes statistically insignificant when robust standard errors are considered.

## 📈 Visualizations

### Actual vs Predicted Prices

![Actual vs Predicted Prices](images/actual_vs_predicted.png)

### Regression Coefficients

![Regression Coefficients](images/coefficients.png)

## ⚙️ Project Workflow

1. **Exploratory Data Analysis (EDA):** Examining price distributions, feature correlations, and the relationship between amenities and property prices.
2. **Data Splitting:** Dividing the dataset into training (70%) and testing (30%) sets.
3. **Preprocessing:** Applying binary encoding, one-hot encoding, and Min-Max scaling.
4. **Baseline Model:** Building an initial Multiple Linear Regression model using all features.
5. **Feature Selection:** Applying RFE with 10-fold cross-validation to select relevant predictors.
6. **Backward Elimination:** Refining the selected features using p-values and VIF.
7. **Model Evaluation:** Comparing R², MAE, RMSE, and residual diagnostics.
8. **Prediction:** Deriving the final regression equation and implementing a `calculate_price()` function.

## 🛠️ Technologies Used

| Technology | Purpose |
|:---|:---|
| Python | Programming language |
| Pandas | Data manipulation |
| NumPy | Numerical computations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Statsmodels | OLS regression and statistical analysis |
| Scikit-learn | Preprocessing, feature selection, and evaluation |
| Jupyter Notebook | Interactive development and analysis |

## 📁 Project Structure

```text
Multilinear-Regression-RFE-and-Backward-Elimination/
│
├── data/
│   └── Housing.csv
│
├── notebooks/
│   └── housing_price_regression.ipynb
│
├── images/
│   ├── actual_vs_predicted.png
│   └── coefficients.png
│
├── requirements.txt
│
└── README.md
