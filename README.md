# Comparing Classifier Performance Analyzing Phone Marketed Bank Products

## Overview

This project aims to compare performance of difference classifier models in analyzing and predicting successfully phone marketed bank products. Data is from a Portugese banking institution and is a collection of the results of multiple marketing campaigns. Data was sourced from the [UCI Machine Learning repository](https://archive.ics.uci.edu/dataset/222/bank+marketing) and more information can be gathered from the [CRISP-DM-BANK pdf](CRISP-DM-BANK.pdf) included.

## Bottom Line Up Front

## Dataset

The dataset contains ~41,000 marketing call data records, with attributes such as:

- the marketing target's age, job, marital status, education, credit default status, housing loan status, personal loan status, contact communication type
- temporal data, such as month, day of the week, duration of latest call
- marketing campain data, such as campaign contact number, number of days since last contact, outcome of the previous marketing campaign
- external relevant quarterly indicators, such as employment variation rate, consumer price index, consumer confidence index, euribor 3 month rate, and number of employees

 The predicted data focused on whether the client subscribed to a term deposit product.

## Methodology

### Preprocessing

- Cyclical features (month, day of the week): processed and leveraged in all models except Decision Tree
- Categorical features: imputed with most frequent as missing values were not indicative of meaning
- Numeric features: imputed with -1 as either no missing values or missing values retained meaning (pdays)
- Map target variable feature to 0 and 1 for modeling simplicity

### Modeling

- Baseline Classifier
- Logistic Regression
- K Nearest Neighbors
- Support Vector Machines
- Decision Trees

### Evaluation

Assessment included various modeling statistics to determine best model performance.

- Training time
- Training Accuracy
- Testing Accuracy
- Recall
- Precision
- F1
- ROC AUC

Evaluation of the best model included dissecting which features were responsible for acheiving the best results.

## Findings

## Next Steps

## Supporting Charts