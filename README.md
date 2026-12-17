# Credit Card Fraud Detection

## About the Project

This project explores credit card fraud detection using Machine Learning classification algorithms.

The main objective is to identify fraudulent transactions in a highly imbalanced dataset.

## Dataset

The dataset contains credit card transactions and is available through TensorFlow's public dataset repository.

- Source: [Credit Card Fraud Dataset](https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv)
- Target variable: `Class`
- `0`: Legitimate transaction
- `1`: Fraudulent transaction

## Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- XGBoost
- SHAP

## Methodology

The project explores:

- Data exploration and preprocessing
- Train-test split with stratification
- Logistic Regression
- Random Forest
- XGBoost
- Classification metrics: Precision, Accuracy, Recall and F1-score
- ROC and Precision-Recall curves
- Custom classification thresholds
- Hyperparameter tuning with GridSearchCV
- Model interpretation using Feature Importance and SHAP

## Results

The models are evaluated with particular attention to Recall, since identifying fraudulent transactions is especially important in this problem.

## Author

[Marina Fagundes](https://github.com/marinafagundes)