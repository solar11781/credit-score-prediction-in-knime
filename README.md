
# Credit Score Prediction using KNIME

This project focuses on **data cleaning, preprocessing, and predictive modeling** using the **KNIME Analytics Platform**.  
The goal was to predict customers' **credit score categories** based on their financial attributes by applying end-to-end **data science workflows**.

---

## Overview

- **Dataset**: 100,000 customer records with 24 financial attributes.
- **Objective**: Predict the **Credit_Score** class (`Good`, `Standard`, `Poor`).
- **Tools Used**: KNIME Analytics Platform version 4.7.1
- **Techniques Applied**:
  - Data cleaning and preprocessing
  - Feature engineering
  - Feature selection using **Genetic Algorithm**
  - Building and evaluating **Naïve Bayes** and **Random Forest** classifiers

---

## Project Workflow

### **1. Data Cleaning & Preprocessing**
The dataset contained numerous missing, inconsistent, and noisy values. Several cleaning steps were applied:

- **Attribute removal**:
  - Removed irrelevant attributes (e.g. `Name`) that do not affect predictions.
- **Handling missing values**:
  - Removed rows with missing critical attributes like `Age`, `Annual_Income`, `Num_Bank_Accounts`, etc.
  - Applied **Next Value** and **Previous Value** strategies to impute missing string and numeric data.
- **Data formatting & validation**:
  - Converted columns with non-numeric symbols (e.g. `Annual_Income`, `Outstanding_Debt`) into numeric format.
  - Cleaned infeasible values (e.g. negative salaries, negative credit card counts).
- **Feature transformations**:
  - Extracted numerical months from `Credit_History_Age` into a new attribute `Total_CHA`.
  - Simplified `Type_of_Loan` by keeping only the first mentioned loan type.
  - Binned `Changed_Credit_Limit` into six numerical ranges for better classification.

---

### **2. Feature Selection**
- Applied the **Feature Selection Loop** node in KNIME.
- Used a **Genetic Algorithm** to identify the **most relevant features**.
- Excluded the class label during feature selection.
- Final training dataset contained **72,742 tuples** and **11 selected features**.

---

### **3. Predictive Modeling**

#### **Naïve Bayes Classifier**
- **Results**:
  - **Accuracy**: ~61.9%
  - **Precision (Good)**: 48.4%
  - **Recall (Good)**: 80.9%
- **Conclusion**: Model suffers from low precision, misclassifying many risky customers as “Good”.

#### **Random Forest Classifier**
- **Results**:
  - **Accuracy**: ~77.9%
  - **Precision (Good)**: 72.3%
  - **Recall (Good)**: 70.8%
  - **Cohen’s Kappa**: 0.634
- **Conclusion**: **Random Forest** outperformed Naïve Bayes in terms of overall accuracy and precision, making it a better model for minimizing lending risks.