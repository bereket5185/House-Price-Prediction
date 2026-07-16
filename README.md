# House Price Prediction

Comparing univariate, bivariate, and multivariate Linear Regression models to predict house prices, with the multivariate model achieving an R² score of 0.649.

## Overview

This project builds and evaluates three Linear Regression models of increasing complexity to predict house prices from property features. It also includes an interactive prediction interface and error analysis.

## Dataset

- **File:** `Housing.csv`
- **Size:** 545 rows, 13 columns
- **Features:**

| Type        | Columns                                                                 |
|-------------|-------------------------------------------------------------------------|
| Numerical   | `price` (target), `area`, `bedrooms`, `bathrooms`, `stories`, `parking` |
| Binary      | `mainroad`, `guestroom`, `basement`, `hotwaterheating`, `airconditioning`, `prefarea` (yes/no) |
| Categorical | `furnishingstatus` (unfurnished / semi-furnished / furnished)            |

## Methodology

1. Load and explore the dataset (EDA: describe, value counts, null checks)
2. Visualizations: price distribution histogram, area vs. price scatter plot, bedrooms vs. price boxplot, correlation heatmap
3. Encode categorical variables: yes/no → 0/1, furnishingstatus → ordinal (0/1/2)
4. Define three feature sets:
   - **Univariate:** `area` only
   - **Bivariate:** `area` + `bathrooms`
   - **Multivariate:** all features
5. 80/20 train/test split with `StandardScaler` normalization
6. Train and evaluate each model (MAE, RMSE, R²)
7. Interactive prediction: input house features to get a predicted price
8. Error analysis: identify the 10 houses with the largest prediction errors

## Results

| Model        | MAE       | RMSE      | R² Score |
|--------------|-----------|-----------|----------|
| Univariate   | 1,474,748 | 1,917,104 | 0.273    |
| Bivariate    | 1,295,658 | 1,698,621 | 0.429    |
| Multivariate |   979,680 | 1,331,071 | **0.649**|

- The multivariate model significantly outperforms the simpler models (R² = 0.649).
- Large errors persist on premium/luxury properties (up to ~5.3M), suggesting non-linear relationships that Linear Regression cannot fully capture.

## Tech Stack

- Python
- scikit-learn (`LinearRegression`, `StandardScaler`)
- pandas, numpy
- matplotlib, seaborn
- Jupyter Notebook

## Usage

```bash
# Install dependencies
pip install scikit-learn pandas numpy matplotlib seaborn jupyter

# Launch the notebook
jupyter notebook "House Price Prediction_2 (1).ipynb"
```
