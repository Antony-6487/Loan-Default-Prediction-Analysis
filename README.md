# Loan-Default-Prediction-Analysis

This project builds a **machine learning model to predict loan default** using customer demographic, performance, and previous loan data. The goal is to classify whether a loan is likely to be **Good (1)** or **Bad (0)**, enabling smarter lending decisions.

---

## 📌 Project Overview

Many lending companies face the challenge of predicting which customers are likely to **default on loans**. SuperLender, a local digital lending company, aims to use data science to improve its **credit risk assessment**.  
The two key factors considered are:
- **Willingness to pay**
- **Ability to pay**

This project applies a series of **data cleaning**, **feature engineering**, and **machine learning** techniques to build a reliable binary classification model that predicts the likelihood of loan default.

---

## 📂 Dataset Description

The project uses several CSV files containing customer and loan information:

| File Name              | Description |
|-------------------------|-------------|
| `traindemographics.csv` | Training demographic data |
| `trainperf.csv`         | Training loan performance data |
| `trainprevloans.csv`    | Previous loans history for training customers |
| `testdemographics.csv`  | Demographic data for the test set |
| `testperf.csv`          | Loan performance data for the test set |
| `testprevloans.csv`     | Previous loan history for test customers |
| `SampleSubmission.csv`  | Required submission format for predictions |

The **target variable** is `Good_Bad_flag`:
- `1` = Good loan (repaid successfully)  
- `0` = Bad loan (defaulted)

---

## 🧹 Data Preprocessing

Steps performed before modeling:

- Handling **missing values** using mean/median for numeric and mode for categorical features  
- Encoding categorical variables using **One-Hot Encoding**  
- Creating new **engineered features** such as:
  - `FamilySize` (example)
  - Number of previous loans
  - Ratios or aggregates based on loan history  
- Dropping irrelevant or duplicate features
- Scaling numerical features where necessary

---

## 🤖 Model Training

Several models were trained and evaluated:

| Model                   | Description | Performance |
|--------------------------|-------------|-------------|
| Logistic Regression      | Baseline linear model | 🎯 Baseline |
| Random Forest            | Tree-based ensemble model | ✅ Improved |


The best-performing model was selected based on **validation accuracy**, **F1-score**, and **ROC-AUC**.

---

## 📈 Evaluation Metrics

The main evaluation metric is:

- **Error Rate** → Percentage of loans predicted incorrectly.

Additional metrics used for deeper evaluation:
- Accuracy  
- Precision / Recall / F1-score  
- Confusion matrix  
- ROC-AUC curve

---

## 📝 Submission Format(Zindi)

The final submission file must follow this structure:

