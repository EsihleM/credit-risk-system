Credit Risk Prediction Project
Overview

This project is a machine learning model that predicts whether a customer is likely to default on a loan based on their financial information.
It simulates how financial institutions assess credit risk before approving loans.

Objective

To build a simple and effective classification model that categorizes customers as:

Low Risk (likely to repay loan)
High Risk (likely to default)
Dataset Features

The model uses the following financial features:

person_income → Customer income
loan_amnt → Loan amount requested
loan_int_rate → Interest rate of the loan
loan_percent_income → Loan as a percentage of income
loan_status → Target variable (0 = No Default, 1 = Default)
🛠️ Tools & Technologies
Python
Pandas
Scikit-learn
Logistic Regression
Jupyter Notebook
Machine Learning Model

The project uses Logistic Regression, a classification algorithm used for predicting binary outcomes.

Workflow
Load dataset
Clean and prepare data
Select features and target variable
Split data into training and testing sets
Train Logistic Regression model
Evaluate accuracy
Make predictions on new data
Example Prediction

A sample input:

Income: 50,000
Loan Amount: 10,000
Interest Rate: 15%
Loan % of Income: 20%

Output:

HIGH RISK (likely to default)
Results

The model successfully predicts credit risk using basic financial indicators and demonstrates how machine learning can support financial decision-making.

Future Improvements
Add more advanced models (Random Forest, XGBoost)
Improve feature engineering
Build a simple web app (Flask or Streamlit)
Add data visualizations dashboard

Author

Esihle Mkhusane
Software Engineering Graduate
Python | SQL | Machine Learning


This project was built for learning purposes and demonstrates foundational machine learning skills in financial risk prediction.
