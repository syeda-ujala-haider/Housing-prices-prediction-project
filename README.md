# 🏠 Housing Price Prediction

## 📌 Overview
This project focuses on **Exploratory Data Analysis (EDA)** and **baseline price prediction** using Linear Regression.  
The objective is to understand the factors that influence house prices and apply a simple regression model as a starting point.

This is a **learning-focused project**, not a production-level system.

---

## 📊 Dataset
- Each row represents a house
- Target variable: **price**
- Features include:
  - Numerical: area, bedrooms, bathrooms
  - Categorical: location, furnishing status

The dataset reflects real-world conditions, including **skewness and outliers**.

---

## 🔍 Exploratory Data Analysis (EDA)
The following steps were performed:

- Dataset inspection and summary statistics
- Missing value analysis
- Distribution analysis of house prices
- Relationship analysis between features and price
- Categorical feature impact analysis
- Correlation analysis for multicollinearity
- Outlier detection using boxplots

### Key Insights
- House price increases strongly with **property size**
- Location plays a major role in pricing
- Price distribution is **right-skewed**
- Some features are correlated with each other
- Outliers represent high-end properties and were retained



## 🧠 Modeling
- Model used: **Linear Regression**
- Data split into training and testing sets
- Model evaluated using standard regression metrics

The model is used as a **baseline**, not as an optimized solution.


## ⚠️ Limitations
- Only one basic model was applied
- Minimal feature engineering
- No hyperparameter tuning
- Advanced models were not explored



## 🚀 Future Improvements
- Feature scaling and transformations
- Ridge and Lasso regression
- Better handling of multicollinearity
- Error and residual analysis
- Comparison with multiple models

---

## 🛠️ Tools & Libraries
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

---

## 🎯 Learning Outcome
This project demonstrates:
- Understanding of a standard data analysis workflow
- Ability to perform structured EDA
- Awareness of model assumptions and limitations

---

## 📎 Note
This project is intended for **educational purposes** and reflects a **beginner-level implementation**.
