# 🏠 House Price Prediction — Linear Regression & Random Forest

A supervised machine learning project predicting house sale prices.
Built as part of my Data Science learning journey.

---

## 📌 Project Overview

This project builds and compares two ML models trained on 1,460 house
sales to predict SalePrice. It starts with a Linear Regression baseline
then applies feature engineering and a Sklearn Pipeline with Random Forest
to significantly improve performance.

**Business Goal:** Given house features, predict sale price as accurately
as possible.

---

## 📂 Dataset

- **Source:** [House Prices — Advanced Regression Techniques](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques)

---

## 🔑 Features Used

**Original:**
- OverallQual, GrLivArea, GarageCars, TotalBsmtSF
- FullBath, YearBuilt, TotRmsAbvGrd, Fireplaces

**Engineered:**
- TotalSF — combined basement, first and second floor area
- HouseAge — years between built and sold
- TotalBaths — all bathrooms combined
- QualityArea — OverallQual × GrLivArea
- YearsSinceRemodel — years since last renovation

---

## 🛠️ What Was Done

- Loaded and inspected 1,460 rows and 81 columns
- Selected 8 impactful numeric features for baseline model
- Trained Linear Regression baseline
- Engineered 5 new features from existing columns
- Built Sklearn Pipeline — imputation, scaling, Random Forest
- Evaluated and compared both models
- Visualised Actual vs Predicted for both models

---

## 📊 Model Results

| Metric | Linear Regression | Random Forest + FE |
|---|---|---|
| R² Score | 0.8022 | 0.8953 |
| MAE | $24,936 | $18,225 |
| Improvement | — | +0.093 R² / -$6,711 MAE |

---

## 🧰 Tools & Libraries

- Python 3
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## 📁 File Structure
house-price-prediction/
│
├── analysis.ipynb        # Main ML notebook
├── train.csv             # Dataset
└── README.md             # Project documentation

---

## 💡 Key Learnings

- Feature engineering often matters more than model selection
- Combining related columns into one feature gives models clearer signals
- Sklearn Pipelines prevent data leakage and simplify deployment
- Random Forest handles non-linear relationships Linear Regression misses
- R² and MAE together tell a more complete story than either alone

---

## 👤 Author

**Lindokuhle Nyoka**
[GitHub](https://github.com/lk-nyoka) · [LinkedIn](https://linkedin.com/in/lindokuhle-nyoka-982019245)