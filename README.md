# Geldium – Customer Delinquency Prediction

## 1. Project Overview
This project focuses on analysing customer financial and behavioural data to understand delinquency risk. The objective is to explore customer payment patterns, identify data quality issues, and propose a predictive modelling approach to identify customers who may become delinquent.

This project is part of a virtual data analytics experience involving Geldium and Tata iQ.

## 2. Project Objectives
- Understand the customer financial dataset.
- Identify and handle missing and inconsistent data.
- Perform Exploratory Data Analysis (EDA).
- Analyse customer delinquency patterns.
- Develop a conceptual predictive modelling plan.
- Recommend ways to evaluate model performance and fairness.

## 3. Dataset Description
The dataset contains 500 customer records and 19 original columns.

Important columns include:
- Customer_ID
- Age
- Income
- Credit_Score
- Credit_Utilization
- Missed_Payments
- Delinquent_Account
- Loan_Balance
- Debt_to_Income_Ratio
- Employment_Status
- Account_Tenure
- Credit_Card_Type
- Location
- Month_1 to Month_6

**Target Variable:** `Delinquent_Account`
- 0 = Non-delinquent
- 1 = Delinquent

## 4. Data Cleaning and Preprocessing
- Identified missing values in Income, Loan_Balance and Credit_Score.
- Handled missing numerical values using median imputation.
- Standardised inconsistent Employment_Status labels.
- Identified four Credit_Utilization values above 100% and flagged them for review.
- Standardised monthly payment history into numerical categories.
- Checked for duplicate records and Customer_ID values.

## 5. Exploratory Data Analysis (EDA)
Performed exploratory analysis to understand:
- Overall delinquency distribution.
- Customer financial characteristics.
- Credit utilisation and missed payment patterns.
- Employment status and delinquency.
- Customer payment history.

### Key Findings
- Total customers: 500
- Non-delinquent customers: 420 (84%)
- Delinquent customers: 80 (16%)
- Missing values were identified and addressed during preprocessing.
- Some credit utilisation values require further validation.
- Relationships between individual features and delinquency were generally weak or inconsistent.

## 6. Predictive Modelling Plan
**Proposed Model:** Logistic Regression

Logistic Regression is proposed because the target variable is binary. It can estimate the probability of a customer becoming delinquent and provides interpretable results.

### Selected Features
- Credit_Utilization
- Missed_Payments
- Income
- Debt_to_Income_Ratio
- Account_Tenure

### Model Evaluation
The proposed evaluation metrics are:
- Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC

Fairness will also be reviewed across relevant customer groups.

**Note:** This is a conceptual modelling plan. An actual machine learning model has not yet been trained.

## 7. Tools and Technologies
- Microsoft Excel
- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook
- Git and GitHub
- ChatGPT (GenAI assistance)

## 8. Project Limitations
- The dataset contains only 500 customer records.
- The delinquency target is imbalanced.
- Some data quality issues require source validation.
- Further testing is required before using a predictive model for real financial decisions.

## 9. Conclusion
This project demonstrates the data analytics workflow, from understanding and cleaning customer data to performing EDA and preparing a predictive modelling strategy. The findings provide a foundation for further credit risk analysis and responsible model development.

## 10. Author
**Nikhil Kumar Behera**

GitHub: https://github.com/nikhilbehera

LinkedIn: https://www.linkedin.com/in/nikhilb002/
