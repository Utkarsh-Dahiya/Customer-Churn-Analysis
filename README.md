# 📊 Customer Churn Analysis

## 📌 Project Overview

Customer churn is one of the biggest challenges faced by subscription-based businesses. Understanding why customers leave can help organizations improve customer retention, reduce revenue loss, and develop effective business strategies.

This project performs a complete Exploratory Data Analysis (EDA) and Data Preprocessing on the IBM Telco Customer Churn dataset. The project focuses on understanding customer behavior, identifying important churn factors, cleaning the dataset, and preparing it for future machine learning applications.

---

## 🎯 Objectives

- Perform comprehensive Exploratory Data Analysis (EDA)
- Assess and improve data quality
- Handle missing values and duplicate records
- Detect and analyze outliers
- Explore customer demographics and service usage
- Identify key factors influencing customer churn
- Encode categorical features
- Scale numerical features
- Prepare a clean dataset for future predictive modeling

---

## 📂 Dataset Information

- **Dataset:** IBM Telco Customer Churn
- **Records:** 7043 (Original)
- **Features:** 21 (Original)
- **Target Variable:** Churn

After preprocessing:

- **Records:** 7010
- **Features:** 20 (before encoding)

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

# 📈 Project Workflow

Business Understanding

↓

Data Loading

↓

Data Exploration

↓

Data Quality Assessment

↓

Data Cleaning

↓

Exploratory Data Analysis

↓

Outlier Detection

↓

Feature Encoding

↓

Feature Scaling

↓

Business Insights

↓

Export Preprocessed Dataset

---

## 🧹 Data Cleaning

The following preprocessing steps were performed:

- Removed customerID column
- Converted TotalCharges to numeric format
- Handled missing values
- Removed duplicate records
- Corrected data types

---

## 📊 Exploratory Data Analysis

The analysis includes:

### Univariate Analysis

- Customer Demographics
- Services
- Account Information
- Numerical Features

### Bivariate Analysis

Relationship between Churn and:

- Gender
- Senior Citizen
- Partner
- Dependents
- Contract Type
- Internet Service
- Online Security
- Tech Support
- Payment Method
- Monthly Charges
- Total Charges
- Tenure

### Multivariate Analysis

- Correlation Heatmap
- Pair Plot
- Correlation Matrix

---

## ⚙️ Data Preprocessing

- One-Hot Encoding
- Feature Scaling using StandardScaler

---

# 📌 Key Business Insights

- Customers with month-to-month contracts exhibit the highest churn.
- Long-tenure customers are significantly less likely to churn.
- Customers with higher monthly charges show increased churn.
- Customers without Tech Support have higher churn rates.
- Customers without Online Security are more likely to leave.
- Fiber Optic users experience higher churn than DSL users.
- Electronic Check users show relatively high churn.
- Senior Citizens have a higher tendency to churn.
- Customers without dependents churn more frequently.
- Gender has minimal influence on churn.

---

# 📁 Repository Structure

```text
Customer-Churn-Analysis/
│
├── data/
├── notebook/
├── images/
├── README.md
├── requirements.txt
└── LICENSE
```

---

## 🚀 Future Work

- Build Customer Churn Prediction Models
- Compare multiple machine learning algorithms
- Perform Hyperparameter Tuning
- Deploy the model using Streamlit

---

## 📜 License

This project is intended for learning and portfolio purposes.
