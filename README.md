# 🏠 House Price Prediction — Linear Regression

A supervised machine learning project predicting house sale prices
using Linear Regression. Built as part of my Data Science learning journey.

---

## 📌 Project Overview

This project builds a Linear Regression model trained on 1,460 house
sales to predict SalePrice based on 8 key features. It covers the full
ML workflow — data cleaning, feature selection, model training, evaluation,
and visualisation.

**Business Goal:** Given a set of house features, predict the sale price
as accurately as possible.

---

## 📂 Dataset

- **Source:** [House Prices — Advanced Regression Techniques](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques)

---

## 🔑 Features Used

- GrLivArea — Above ground living area
- BedroomAbvGr — Number of bedrooms
- FullBath — Number of full bathrooms
- GarageCars — Garage capacity
- YearBuilt — Year the house was built
- OverallQual — Overall quality rating
- TotalBsmtSF — Total basement area
- 1stFlrSF — First floor area

---

## 🛠️ What Was Done

- Loaded and inspected 1,460 rows and 81 columns
- Identified and removed columns with high missing values
- Selected 8 most impactful numeric features
- Split data 80/20 into training and test sets
- Trained a Linear Regression model using Scikit-learn
- Evaluated using MAE and R² Score
- Visualised Actual vs Predicted prices with scatter plot

---

## 📊 Model Results

| Metric | Score |
|---|---|
| R² Score | 0.80 |
| Mean Absolute Error | $24,936 |

The model explains 80% of house price variation using only 8 features.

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

- R² Score measures how much price variation the model explains
- MAE gives the average dollar error on unseen predictions
- train_test_split prevents the model from memorising the data
- More features don't always mean better results — quality over quantity
- Expensive houses are harder to predict — visible in the scatter plot spread

---

## 👤 Author

**Lindokuhle Nyoka**
[GitHub](https://github.com/lk-nyoka) · [LinkedIn](https://linkedin.com/in/lindokuhle-nyoka-982019245)