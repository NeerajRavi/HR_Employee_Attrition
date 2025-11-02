
# 👩‍💼 HR Employee Attrition Prediction

This project uses machine learning to predict employee attrition — identifying whether an employee is likely to leave or stay.
It demonstrates skills in data preprocessing, feature engineering, class imbalance handling, and model evaluation for HR analytics applications.

## 📘 Project Overview

Employee attrition is a key challenge for organizations.
Using historical HR data, this project builds and compares multiple classification models to predict employee turnover.
The focus is on building a balanced, accurate, and explainable prediction pipeline.
## ⚙️ Workflow

Data Preparation

    Removed missing values

    Encoded categorical variables (BusinessTravel, Department, JobRole, MaritalStatus, etc.) using OneHotEncoder

    Scaled numerical features using StandardScaler

    Balanced classes using RandomOverSampler

Feature Selection

    Used SelectKBest with mutual_info_classif to retain the most relevant predictors

Model Training
Trained and evaluated 4 classification algorithms:

    Logistic Regression

    Decision Tree Classifier

    Random Forest Classifier

    XGBoost Classifier (with tuned class weights for imbalance handling)

Model Evaluation

    Accuracy, Precision, Recall, F1-Score

    Confusion Matrix and Classification Report
## 🧠 Tools & Technologies

    Language: Python

    Libraries: pandas, numpy, matplotlib, scikit-learn, imbalanced-learn, xgboost

    Concepts: Classification, HR Analytics, Feature Selection, Imbalanced Data Handling, Model Evaluation
## 📈 Results

XGBoost achieved the best performance after balancing and feature selection.

Random Forest and Logistic Regression also showed strong generalization.

Data balancing improved recall for the minority “Attrition = Yes” class.