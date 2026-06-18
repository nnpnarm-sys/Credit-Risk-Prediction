Credit Risk Prediction using Machine Learning

Project Overview
This project develops a machine learning framework to predict loan default risk using the Home Credit Default Risk dataset.
The objective is to identify high-risk borrowers and investigate the key factors associated with repayment difficulties.

Business Problem
Financial institutions need to assess credit risk before approving loans.
Poor risk assessment can lead to increased defaults and financial losses.
This project explores whether machine learning models can effectively distinguish between low-risk and high-risk applicants.

Dataset
Dataset: Home Credit Default Risk (Kaggle)
Target variable:
- Target = 0 -> No repayment difficulty
- Target = 1 -> Repayment difficulty
Number of observations: 307,511 applicants

Methodology
Data Preparation
- Removed variables with excessive missing values
- Imputed numerical variables using median values
- Imputed categorical variables using "Unknown"
- Applied one-hot encoding
Feature Engineering
Created additional variables:
- AGE_YEARS
- EMPLOYMENT-YEARS
- CREDIT-INCOME-RATIO
- ANNUITY_INCOME_RATIO
- CREDIT_TERM
Models
- Logistic Regression
- Random Forest
Threshold Tuning
Selected threshold = 0.15

