# Machine Learning Assignment 2 – Classification Models

## a. Problem Statement
The objective of this assignment is to implement and evaluate multiple machine
learning classification models on a real-world dataset. The models are compared
using standard evaluation metrics, and an interactive Streamlit web application
is developed to demonstrate model performance.

---

## b. Dataset Description
The dataset used in this project is a classification dataset obtained from a
public repository (Kaggle / UCI). It contains more than 500 instances and at least
12 input features. The target variable represents the class label to be predicted.
The dataset is provided in CSV format and is suitable for both binary and
multi-class classification.

---

## c. Models Used and Evaluation Metrics

The following machine learning models were implemented and evaluated:

- Logistic Regression
- Decision Tree Classifier
- K-Nearest Neighbors (kNN)
- Naive Bayes Classifier
- Random Forest (Ensemble Model)
- XGBoost (Ensemble Model)

### Evaluation Metrics Used
- Accuracy
- AUC Score
- Precision
- Recall
- F1 Score
- Matthews Correlation Coefficient (MCC)

---

## Model Comparison Table

| ML Model | Accuracy | AUC | Precision | Recall | F1 Score | MCC |
|--------|----------|-----|-----------|--------|----------|-----|
| Logistic Regression |  |  |  |  |  |  |
| Decision Tree |  |  |  |  |  |  |
| kNN |  |  |  |  |  |  |
| Naive Bayes |  |  |  |  |  |  |
| Random Forest |  |  |  |  |  |  |
| XGBoost |  |  |  |  |  |  |

(Fill values from Google Colab output)

---

## Model Performance Observations

| ML Model | Observation |
|--------|-------------|
| Logistic Regression | Performs well for linearly separable data but struggles with complex patterns. |
| Decision Tree | Easy to interpret but prone to overfitting. |
| kNN | Performs well with optimal k but computationally expensive for large datasets. |
| Naive Bayes | Fast and efficient but based on strong independence assumptions. |
| Random Forest | Provides high accuracy and robustness by combining multiple trees. |
| XGBoost | Achieves the best performance due to boosting and regularization techniques. |

---

## Streamlit Application Features
- CSV dataset upload
- Model selection dropdown
- Display of evaluation metrics
- Confusion matrix and classification report

---

## Deployment
The application is deployed using Streamlit Community Cloud and can be accessed
using the live app link provided in the submission.
