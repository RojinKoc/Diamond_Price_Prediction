# 💎 Diamond Price Prediction

Predicts the price of a diamond from its physical properties (carat, cut, color, clarity and dimensions). Five regression models are compared, and the best one is packaged into a **desktop app (Tkinter)**.

## Dataset
[Diamonds dataset](https://www.kaggle.com/datasets/shivam2503/diamonds): about 54,000 diamonds with 9 features and the price.

## Approach
1. **Cleaning:** drop rows with zero dimensions (`x`, `y`, `z = 0`) and remove outliers in `depth`, `table` and the dimensions
2. **EDA:** pair plots, regression plots, violin plots of price by cut/color/clarity, correlation heatmap
3. **Encoding:** label-encode `cut`, `color` and `clarity`
4. **Modeling:** `StandardScaler` + regressor pipelines, compared with **10-fold cross-validation**

## Results

**Cross-validated RMSE (lower is better):**

| Model | RMSE ($) |
|---|---|
| **XGBoost** | **547.6** |
| Random Forest | 548.0 |
| Decision Tree | 749.8 |
| KNN | 823.6 |
| Linear Regression | 1,348.8 |

**XGBoost on the held-out test set (25%):**

| Metric | Value |
|---|---|
| R² | **0.980** |
| MAE | $280 |
| RMSE | $555 |

## Desktop app
`elmas_tahmin_tkinter.py` is a simple GUI: enter the diamond's properties and get a price estimate. A `py2app` `setup.py` is included to package it as a macOS app.

```bash
pip install joblib numpy scikit-learn xgboost
python diamond_price_prediction/elmas_tahmin_tkinter.py
```

## Repository structure
```
diamond_price_prediction/
├── DiamondPrice.ipynb          # EDA, model comparison, evaluation
├── elmas_tahmin_tkinter.py     # Tkinter desktop app
├── model.pkl                   # trained model used by the app
└── setup.py                    # py2app packaging
```

## Tech
Python · pandas · NumPy · scikit-learn · XGBoost · Matplotlib · Seaborn · Tkinter
