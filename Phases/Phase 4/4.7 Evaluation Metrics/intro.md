# 4.7 Evaluation Metrics

## Introduction

Evaluation metrics are used to measure how well a Machine Learning model performs on unseen data.

After training a model, we need to evaluate its predictions and determine whether it is suitable for solving the business problem.

Different problems require different evaluation metrics. For example, in fraud detection, missing a fraudulent transaction can be more expensive than incorrectly flagging a legitimate transaction.

Therefore, selecting the correct evaluation metric is an important part of Machine Learning.

---

# 1. Classification Evaluation Metrics

Classification models predict categorical outcomes.

Examples:
- Spam or Not Spam
- Fraud or Legitimate
- Customer Will Leave or Stay
- Disease Positive or Negative

## 1.1 Confusion Matrix

A confusion matrix compares actual values with predicted values.

It contains four important components:

| Component | Meaning |
|---|---|
| True Positive (TP) | Correctly predicted positive cases |
| True Negative (TN) | Correctly predicted negative cases |
| False Positive (FP) | Predicted positive but actually negative |
| False Negative (FN) | Predicted negative but actually positive |

Example: In fraud detection:
- TP: Fraud correctly detected.
- TN: Legitimate transaction correctly identified.
- FP: Legitimate transaction incorrectly flagged as fraud.
- FN: Fraudulent transaction incorrectly classified as legitimate.

## 1.2 Precision

Precision measures how many positive predictions were actually positive.

Formula:

Precision = TP / (TP + FP)

Example:

TP = 80  
FP = 20

Precision = 80 / (80 + 20) = 0.80

Precision = 80%

Business Importance:

Precision is important when false positives are expensive.

Examples:
- Avoid blocking legitimate transactions.
- Avoid incorrectly marking emails as spam.
- Avoid unnecessarily rejecting loan applications.

## 1.3 Recall (Sensitivity)

Recall measures how many actual positive cases were correctly identified.

Formula:

Recall = TP / (TP + FN)

Example:

TP = 80  
FN = 20

Recall = 80 / (80 + 20) = 0.80

Recall = 80%

Business Importance:

Recall is important when missing positive cases is expensive.

Examples:
- Detecting fraudulent transactions.
- Identifying patients with potential diseases.
- Detecting security threats.

## 1.4 F1-Score

F1-Score combines Precision and Recall using their harmonic mean.

Formula:

F1 = 2 × (Precision × Recall) / (Precision + Recall)

Example:

Precision = 0.80  
Recall = 0.80

F1 = 2 × (0.80 × 0.80) / (0.80 + 0.80)

F1 = 0.80

Business Importance:

F1-Score is useful when both false positives and false negatives matter.

It provides a balance between Precision and Recall.

## 1.5 ROC-AUC

ROC stands for Receiver Operating Characteristic.

AUC stands for Area Under the Curve.

ROC-AUC measures how well a classification model distinguishes between positive and negative classes across different classification thresholds.

General Interpretation:

| ROC-AUC | Interpretation |
|---|---|
| 1.00 | Perfect discrimination |
| 0.90–0.99 | Excellent |
| 0.80–0.89 | Good |
| 0.70–0.79 | Acceptable |
| 0.50–0.69 | Weak |
| 0.50 | Random-level discrimination |

Business Importance:

ROC-AUC is useful when comparing classification models across different thresholds.

For highly imbalanced datasets, Precision-Recall AUC can provide more useful information about positive-class performance.

---

# 2. Regression Evaluation Metrics

Regression models predict continuous numerical values.

Examples:
- House prices
- Monthly revenue
- Product demand
- Customer spending
- Delivery time

## 2.1 MAE (Mean Absolute Error)

MAE calculates the average absolute difference between actual and predicted values.

Formula:

MAE = (1/n) × Σ |Actual - Predicted|

Example:

| Actual | Predicted | Absolute Error |
|---|---|---|
| 100 | 110 | 10 |
| 200 | 190 | 10 |
| 300 | 320 | 20 |

MAE = (10 + 10 + 20) / 3

MAE = 13.33

Interpretation:

The model's average absolute prediction error is 13.33 units.

Business Importance:

MAE is easy to understand because it uses the same unit as the target variable.

For example, when predicting house prices in PKR, MAE represents the average prediction error in PKR.

## 2.2 RMSE (Root Mean Squared Error)

RMSE calculates the square root of the average squared prediction errors.

Formula:

RMSE = √[(1/n) × Σ(Actual - Predicted)²]

Example:

Errors = 10, 10, 20

RMSE = √[(100 + 100 + 400) / 3]

RMSE = √200

RMSE = 14.14

Business Importance:

RMSE penalizes large prediction errors more heavily than MAE.

Use RMSE when large prediction mistakes have particularly high business costs.

## 2.3 R² (R-Squared)

R² measures how much of the variation in the target variable is explained by the regression model compared with predicting the mean.

Formula:

R² = 1 - (SS_res / SS_tot)

Where:

- SS_res = Sum of squared residuals.
- SS_tot = Total sum of squares.

Interpretation:

| R² Value | Meaning |
|---|---|
| 1.0 | Perfect predictions |
| 0.9 | Explains 90% of target variation |
| 0.7 | Explains 70% of target variation |
| 0 | No improvement over mean prediction |
| Negative | Worse than predicting the mean |

Business Importance:

R² helps understand how much variation a model explains.

However, it does not tell us the average prediction error in the original units.

---

# 3. Comparison of Evaluation Metrics

| Metric | Model Type | Main Purpose |
|---|---|---|
| Precision | Classification | Reduce false positives |
| Recall | Classification | Reduce false negatives |
| F1-Score | Classification | Balance precision and recall |
| ROC-AUC | Classification | Measure class discrimination |
| MAE | Regression | Measure average absolute error |
| RMSE | Regression | Penalize large errors |
| R² | Regression | Measure explained variation |

---

# 4. Selecting Metrics Based on Business Costs

Different businesses have different priorities.

| Business Scenario | Recommended Metric | Reason |
|---|---|---|
| Fraud Detection | Recall | Missing fraud is expensive |
| Spam Detection | Precision | Avoid blocking legitimate emails |
| Medical Screening | Recall | Avoid missing potential patients |
| Loan Approval | Precision and Recall | Balance financial risk and missed opportunities |
| Product Demand Forecasting | MAE / RMSE | Measure forecasting errors |
| House Price Prediction | MAE / RMSE / R² | Evaluate price predictions |
| Delivery Time Prediction | MAE | Understand average prediction error |

Important Principle:

Never select an evaluation metric just because it is popular.

Select it based on the financial, operational or human consequences of incorrect predictions.

---

# 5. Important Concepts

1. High accuracy does not always mean a good model.
2. Precision focuses on reducing false positives.
3. Recall focuses on reducing false negatives.
4. F1-Score balances Precision and Recall.
5. ROC-AUC evaluates classification discrimination across thresholds.
6. MAE measures average absolute prediction errors.
7. RMSE penalizes large prediction errors more heavily.
8. R² measures explained variation.
9. Business costs should guide metric selection.
10. Always evaluate models using unseen test data.

---

# 6. Practical Implementation with Python

We will use Scikit-learn to calculate classification and regression evaluation metrics.

Required Libraries:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn
```

Classification metrics:

- Confusion Matrix
- Precision
- Recall
- F1-Score
- ROC-AUC

Regression metrics:

- MAE
- RMSE
- R²

These metrics will be implemented and compared in a Jupyter Notebook.

