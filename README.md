# Financial Stress Prediction Using Machine Learning

## Project Overview

This project uses machine learning to predict whether a customer is likely to experience liquidity stress within the next 30 days.

The analysis uses customer demographic information, mobile money transactions, account balances, and financial activity patterns.

## Project Objectives

- Explore and understand the dataset.
- Identify patterns associated with financial stress.
- Prepare data for machine learning.
- Train and compare Logistic Regression and Random Forest models.
- Evaluate model performance.
- Identify important predictive features.
- Generate predictions for new customer records.

## Machine Learning Models

1. Logistic Regression
2. Random Forest Classifier

## Key Findings

- The training dataset contains 40,000 customer records.
- 85% of the training records belong to the no-stress class.
- 15% belong to the liquidity-stress class.
- Random Forest achieved 87.06% accuracy at the default threshold.
- Logistic Regression achieved 70% recall for the stress class.
- Random Forest achieved 64% recall for the stress class at a threshold of 0.3.

## Final Predictions

The selected Random Forest model generated predictions for 30,000 test records using a threshold of 0.3.

The predictions are saved in `financial_stress_predictions.csv`.

## Project Tools

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Conclusion

This project demonstrates how machine learning can help identify customers who may experience liquidity stress and support better financial risk monitoring.
