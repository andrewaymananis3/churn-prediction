# Customer Churn Prediction

## Overview
This project predicts which telecom customers are likely to cancel their 
subscription using machine learning. The goal is to help the business 
identify at-risk customers early so the retention team can intervene 
before losing them.

## Dataset
- Source: IBM Telco Customer Churn (Kaggle)
- Size: 7,043 customers and 21 features
- Target: Churn column (Yes/No)

## Results
Logistic Regression was selected as the final model due to its highest 
recall on churners (78%) — catching at-risk customers is the priority 
over overall accuracy.

## Key Findings
- Total charges and monthly charges are the strongest churn drivers
- New customers with low tenure have significantly higher churn risk
- Month-to-month contract customers churn far more than annual contracts
- Electronic check payment users show higher churn rates

## Business Recommendations
- Offer new customers a discounted annual contract in their first 3 months
  to build early loyalty before they decide to leave
- Create a retention program targeting high monthly charge customers
  with better plans or added value services
- Flag electronic check customers as higher risk and encourage automatic
  payment methods which correlate with lower churn

## Tools & Libraries
Python, Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn, Plotly
