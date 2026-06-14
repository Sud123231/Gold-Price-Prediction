# Gold Price Prediction using Machine Learning

## Overview

This project focuses on predicting gold prices using Machine Learning techniques. The dataset is analyzed and preprocessed to identify relationships between market indicators and gold prices. A Random Forest Regressor model is trained to predict gold prices and evaluated using the R² Score metric.

## Problem Statement

Gold is one of the most important investment assets, and its price is influenced by multiple economic and financial factors. The objective of this project is to build a machine learning model capable of predicting gold prices based on historical market data.

## Technologies Used

* Python
* NumPy
* Pandas
* Matplotlib
* Seaborn
* Scikit-learn
* Jupyter Notebook / Google Colab

## Dataset

The dataset contains historical gold price information along with related financial indicators.

Features used:

* SPX
* USO
* SLV
* EUR/USD Exchange Rate

Target Variable:

* GLD (Gold Price)

## Project Workflow

1. Data Loading and Exploration
2. Data Cleaning and Missing Value Analysis
3. Statistical Summary of Dataset
4. Correlation Analysis using Heatmaps
5. Feature Selection
6. Train-Test Split
7. Model Training using Random Forest Regressor
8. Prediction on Test Data
9. Performance Evaluation using R² Score
10. Visualization of Actual vs Predicted Prices

## Machine Learning Model

Random Forest Regressor was used for prediction because it can effectively model non-linear relationships and handle complex datasets.

## Evaluation Metric

The model performance was evaluated using:

* R² Score (Coefficient of Determination)

## Results

The trained model demonstrates the ability to predict gold prices using historical financial indicators and shows strong predictive performance based on the obtained R² Score.

## Future Improvements

* Hyperparameter tuning
* Feature engineering
* Comparison with XGBoost and Gradient Boosting models
* Deployment as a web application
* Real-time gold price forecasting

## Author

Developed as a Machine Learning project for learning regression techniques and predictive analytics.
