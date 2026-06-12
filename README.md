# Used Car Price Predictor (Machine Learning) 🚗🤖

An end-to-end Machine Learning pipeline that predicts the fair market value of used cars based on historical data.

## 🧠 Project Overview

This project focuses on building a robust regression model to estimate car prices. It demonstrates comprehensive data cleaning, feature engineering, and hyperparameter tuning to achieve high predictive accuracy.

## ⚙️ Methodology

- **Data Preprocessing:** Handled missing values, removed outliers, and utilized `ColumnTransformer` for intelligent scaling and encoding.
- **Feature Engineering:** \* `StandardScaler` & `MinMaxScaler` for numerical features.
  - `OneHotEncoder` for categorical variables.
- **Model Selection:** Evaluated multiple models and selected **Lasso Regression** as the optimal algorithm.
- **Optimization:** Applied `RandomizedSearchCV` to fine-tune the model, achieving an impressive **R-squared of 0.964**.

## 🛠️ Tech Stack

- Python, Pandas, NumPy
- Scikit-Learn (Pipeline, Lasso Regression, Encoders)
- Matplotlib / Seaborn for Data Visualization
