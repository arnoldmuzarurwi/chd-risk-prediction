# Coronary Heart Disease Risk Prediction Using Machine Learning

This project develops and evaluates multiple machine learning models to predict the **10-year risk of coronary heart disease (CHD)** using demographic, behavioral, and clinical features from the Framingham Heart Study dataset.

The goal is to compare several machine learning algorithms and determine which model most effectively identifies individuals at elevated cardiovascular risk.

---

## Project Overview

Cardiovascular disease remains one of the leading causes of mortality worldwide. Early identification of high-risk individuals allows healthcare providers to intervene through lifestyle changes, medication, or monitoring.

In this project, several machine learning models are trained and evaluated to determine how well patient demographic, behavioral, and clinical variables can predict the probability of coronary heart disease within a 10-year period.

---

## Research Question

Can machine learning models accurately predict the **10-year risk of coronary heart disease (TenYearCHD)** using demographic, behavioral, and clinical risk factors?

---

## Models Implemented

The following machine learning models were developed and evaluated:

- Random Forest
- Neural Network (Multi-Layer Perceptron)
- XGBoost
- Logistic Regression
- Soft-Voting Ensemble Model

Each model was trained using the same preprocessing pipeline and evaluated using classification performance metrics including ROC-AUC.

---

## Key Results

Model performance was compared using **AUC-ROC on the test set**.

| Model | AUC-ROC |
|------|---------:|
| Logistic Regression | **0.6959** |
| Ensemble Model | 0.6692 |
| Random Forest | 0.6553 |

Logistic Regression achieved the highest overall predictive performance and was therefore selected as the preferred model.

These results suggest that the relationships between predictors and coronary heart disease risk may be largely linear, allowing simpler and more interpretable models to perform competitively with more complex algorithms.

---

## Machine Learning Workflow

The analysis follows a standard data science workflow:

1. Exploratory Data Analysis (EDA)
2. Data Preparation and Feature Engineering
3. Model Development
4. Model Evaluation and Comparison
5. Ensemble Modeling
6. Interpretation of Results

---

## Key Insights

Important predictors of CHD risk identified during the analysis include:

- Age
- Systolic blood pressure
- Smoking status
- Cholesterol levels

These findings are consistent with established cardiovascular research.

---

## Repository Structure

```text
CHD-risk-prediction/
│
├── CHD_Risk.ipynb
├── CHD_Risk.html
├── README.md
│
└── data/
    └── framingham.csv
