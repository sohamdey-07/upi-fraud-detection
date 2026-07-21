# UPI Fraud Detection using Machine Learning

## Project Overview

The rapid growth of Unified Payments Interface (UPI) has transformed digital payments in India. Along with this growth, fraudulent transactions have also increased, making accurate fraud detection essential for financial institutions.

This project develops a machine learning based fraud detection system that analyzes transaction characteristics to classify transactions as either **Fraudulent** or **Genuine**. Multiple machine learning algorithms are evaluated to identify the most effective model for fraud detection.

---

## Problem Statement

Financial institutions process millions of UPI transactions every day. Manual fraud detection is slow and ineffective due to the large transaction volume.

The objective of this project is to:

- Analyze transaction patterns
- Identify factors contributing to fraudulent transactions
- Build predictive machine learning models
- Compare model performance
- Recommend the best model for deployment

---

## Dataset

The dataset contains transaction level information including:

- Transaction Type
- Payment Gateway
- Transaction City
- Transaction State
- Transaction Status
- Device Operating System
- Transaction Frequency
- Merchant Category
- Transaction Channel
- Transaction Amount
- Transaction Amount Deviation
- Days Since Last Transaction
- Transaction Date
- Fraud Label

---

## Project Workflow

1. Data Collection
2. Data Cleaning
3. Exploratory Data Analysis
4. Feature Engineering
5. Data Preprocessing
6. Model Development
7. Hyperparameter Tuning
8. Model Evaluation
9. Business Recommendations

---

## Exploratory Data Analysis

The analysis focuses on understanding fraud patterns across different transaction attributes.

Key analyses include:

- Fraud distribution
- Transaction amount analysis
- Merchant category analysis
- Payment gateway analysis
- Transaction frequency analysis
- Device OS analysis
- Geographic fraud distribution
- Monthly fraud trends

---

## Machine Learning Models

The following classification algorithms were implemented and compared:

- Decision Tree
- Random Forest
- Gradient Boosting
- XGBoost

Hyperparameter tuning was performed using GridSearchCV to improve model performance.

---

## Model Evaluation Metrics

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1 Score
- ROC AUC Score

These metrics provide a comprehensive assessment of fraud detection performance while balancing false positives and false negatives.

---

## Results

After hyperparameter tuning and model comparison, the Random Forest Classifier achieved the best overall performance.

| Metric | Score |
|---------|-------|
| Accuracy | 96.15% |
| Precision | 90.63% |
| Recall | 93.55% |
| F1 Score | 92.06% |
| ROC AUC | 95.26% |

The model effectively balances precision and recall, enabling accurate identification of fraudulent transactions while minimizing false positives. Its high ROC AUC score demonstrates strong discriminatory power between genuine and fraudulent transactions.

---

## Business Insights

Some important insights obtained from the analysis include:

- Certain merchant categories exhibited a higher proportion of fraudulent transactions.
- Fraud occurrence varied across payment gateways.
- Transaction frequency and amount deviation were strong indicators of fraud.
- Geographic variations revealed regions with relatively higher fraud concentration.
- Ensemble learning models significantly outperformed a standalone Decision Tree.

---

## Business Recommendations

- Deploy the Random Forest model for real time fraud detection.
- Implement risk based authentication for suspicious transactions.
- Continuously retrain the model using new transaction data.
- Monitor high risk merchants, payment gateways, and transaction locations.
- Combine machine learning predictions with rule based fraud detection.
- Track business KPIs such as fraud detection rate, false positive rate, and financial loss prevented.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Plotly
- Scikit-learn
- XGBoost
- Jupyter Notebook


---


## Author

**Soham Dey**

B.Tech, NIT Agartala
