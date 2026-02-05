# Internship-ML-Regression--House-Price
# 🏠 House Price Prediction – EDA, Feature Engineering & Modeling

This project focuses on predicting house sale prices using the **House Prices dataset**.  
It demonstrates a complete **end-to-end machine learning workflow**, from data exploration to model training and submission file generation.

---

## 📌 Problem Statement
The objective of this project is to predict the **SalePrice** of residential houses based on various numerical and categorical features such as location, zoning, area, and construction details.

Accurate price prediction helps:
- Understand key factors influencing house prices
- Support real estate valuation and decision-making
- Build scalable regression-based ML solutions

---

## 📂 Dataset Overview
- **Training data:** Contains house features along with `SalePrice`
- **Test data:** Contains house features without target values
- Mix of **numerical** and **categorical** variables
- Includes missing values and skewed distributions

---

## 🔍 Exploratory Data Analysis (EDA)

### Target Variable Analysis
- Visualized `SalePrice` using:
  - Histogram
  - Boxplot
- Identified right-skewed distribution and presence of outliers

### Outlier Inspection
- Used **Z-score analysis** to detect extreme values
- Helped understand variance and distribution of house prices

---

## 🧹 Data Preprocessing

### 1️⃣ Feature Type Separation
- Identified:
  - **Numerical columns**
  - **Categorical columns**
- Excluded target variable (`SalePrice`) from features

---

### 2️⃣ Handling Missing Values

#### Numerical Features
- Imputed missing values using **median**
- Robust to outliers and skewed data

```text
Strategy: SimpleImputer (median)
