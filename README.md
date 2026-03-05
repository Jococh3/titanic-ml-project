# Titanic Survival Prediction (Machine Learning)

Machine learning project predicting survival on the Titanic dataset using logistic regression and random forest models.

## Overview

This project builds machine learning models to predict passenger survival on the Titanic using the Kaggle Titanic dataset.

The goal of this project is to demonstrate a complete machine learning workflow including:

- exploratory data analysis (EDA)
- data cleaning
- feature engineering
- model training
- model evaluation

Dataset source:  
https://www.kaggle.com/competitions/titanic

---

## Project Structure
titanic-ml-project
│
├── notebook
│ titanic_ml.ipynb
│
├── data
│ train.csv
│ test.csv
│
├── images
│ charts
│
├── src
│
├── README.md
└── requirements.txt


---

## Exploratory Data Analysis

Several visualizations were created to understand the relationship between passenger characteristics and survival.

### Survival Distribution
![Survival Distribution](images/charts/survival_distribution.png)

### Survival by Gender
![Survival by Gender](images/charts/survival_by_gender.png)

### Survival by Passenger Class
![Survival by Class](images/charts/survival_by_class.png)

---

## Feature Engineering

Categorical variables were converted into numerical features using one-hot encoding.

Features used for modeling include:

- Passenger class
- Age
- Fare
- Gender
- Embarkation port
- Number of siblings/spouses
- Number of parents/children

Missing values were handled using median and mode imputation.

---

## Machine Learning Models

Two models were trained and evaluated:

**Logistic Regression**

- Baseline classification model
- Interpretable linear model

**Random Forest**

- Ensemble model
- Captures nonlinear relationships

---

## Model Evaluation

### Confusion Matrix
![Confusion Matrix](images/charts/confusion_matrix.png)

### ROC Curve
![ROC Curve](images/charts/roc_curve.png)

The Random Forest model achieved slightly better performance than Logistic Regression.

---

## Feature Importance

Random Forest feature importance highlights which variables most influenced survival predictions.

![Feature Importance](images/charts/feature_importance.png)

The most important predictors included:

- Gender
- Passenger class
- Fare
- Age

---

## Key Insights

- Women were significantly more likely to survive than men.
- First-class passengers had the highest survival rates.
- Younger passengers and those paying higher fares had improved survival chances.

---

## Tools Used

Python  
Pandas  
NumPy  
Matplotlib  
Seaborn  
Scikit-learn  

---

## How to Run the Project

Install dependencies:
Open the notebook:
