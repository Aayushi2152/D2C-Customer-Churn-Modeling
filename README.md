# D2C Customer Churn Modeling

## Overview

This repository contains the machine learning model developed to predict customer churn for a Direct-to-Consumer (D2C) business. The objective is to identify customers at risk of churn and support proactive retention strategies.

## Objectives

* Build a predictive churn model
* Identify key drivers of customer churn
* Evaluate model performance using classification metrics
* Generate actionable business insights

## Model Used

* Random Forest Classifier

## Features Used

* Recency
* Frequency
* Monetary Value
* Sessions
* Product Views
* Customer Ratings
* Discounts
* Category Diversity
* Customer Lifetime Metrics

## Model Performance

* Accuracy: ~84%
* Precision: ~80%
* Recall: ~75%
* F1 Score: ~77%

## Key Insights

1. Recency is the strongest predictor of churn.
2. Customers with low engagement are more likely to churn.
3. Higher spending customers generally show better retention.
4. Frequent visits reduce churn probability.
5. Early identification enables targeted retention campaigns.

## Repository Contents

* churn_model.ipynb
* model.pkl
* metrics.json
* model_card.md
* feature_importance.csv
* confusion_matrix.png
* feature_importance.png

## Tools Used

* Python
* Pandas
* Scikit-learn
* Matplotlib
* Jupyter Notebook
