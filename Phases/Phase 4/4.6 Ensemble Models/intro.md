# 4.6 Ensemble Models — Random Forests & Gradient Boosting

## Introduction

Ensemble Learning is a machine learning technique that combines multiple models to produce stronger and more reliable predictions.

Instead of depending on a single model, ensemble methods combine predictions from multiple models to improve accuracy, reduce errors, and achieve better generalization.

### Learning Objectives

- Understand ensemble learning.
- Learn Bagging and Boosting techniques.
- Understand Random Forest.
- Understand Gradient Boosting.
- Compare ensemble models with baseline models.
- Evaluate model performance using appropriate metrics.
- Identify and control overfitting.

---

## 1. What is Ensemble Learning?

Ensemble Learning combines multiple machine learning models to generate a final prediction.

For example, three decision trees predict whether a customer will purchase a product:

- Model 1: Yes
- Model 2: Yes
- Model 3: No

Using majority voting, the final prediction is Yes.

### Benefits

- Improved prediction accuracy.
- Reduced model variance.
- Better generalization.
- More reliable predictions.
- Ability to learn complex patterns.

---

## 2. Types of Ensemble Learning

There are three major ensemble techniques:

| Technique | Explanation |
|---|---|
| Bagging | Trains multiple models independently on different samples. |
| Boosting | Trains models sequentially to correct previous errors. |
| Stacking | Combines predictions from multiple models using another model. |

---

## 3. Random Forest

Random Forest is an ensemble learning algorithm based on Bagging.

It combines multiple decision trees to produce a final prediction.

### How Random Forest Works

1. Takes random samples from the training dataset.
2. Builds multiple decision trees.
3. Uses randomly selected features when splitting nodes.
4. Collects predictions from all trees.
5. Combines predictions to produce the final result.

### Prediction Methods

**Classification:** Majority voting.

**Regression:** Average of predictions.

### Important Parameters

| Parameter | Purpose |
|---|---|
| n_estimators | Number of decision trees. |
| max_depth | Maximum depth of each tree. |
| min_samples_split | Minimum samples required to split a node. |
| min_samples_leaf | Minimum samples required in a leaf. |
| max_features | Number of features considered for each split. |

### Python Example

```python
from sklearn.ensemble import RandomForestClassifier

model = RandomForestClassifier(
    n_estimators=100,
    max_depth=5,
    random_state=42
)

model.fit(X_train, y_train)
predictions = model.predict(X_test)
```

### Advantages

- Reduces variance compared with a single decision tree in many cases.
- Handles nonlinear relationships.
- Supports classification and regression.
- Provides feature importance.

### Disadvantages

- Requires more computational resources.
- Can be slower than a single decision tree.
- Less interpretable than individual decision trees.

---

## 4. Gradient Boosting

Gradient Boosting is an ensemble learning algorithm based on Boosting.

It builds models sequentially, where each new model attempts to improve the predictions of the existing ensemble.

### How Gradient Boosting Works

1. Trains an initial model.
2. Calculates prediction errors.
3. Trains another model to learn the remaining errors.
4. Adds the new model's contribution to previous predictions.
5. Repeats the process to improve performance.

### Important Parameters

| Parameter | Purpose |
|---|---|
| n_estimators | Number of boosting stages. |
| learning_rate | Controls the contribution of each tree. |
| max_depth | Maximum depth of individual trees. |
| subsample | Fraction of training samples used for each stage. |
| min_samples_split | Minimum samples required to split a node. |

### Python Example

```python
from sklearn.ensemble import GradientBoostingClassifier

model = GradientBoostingClassifier(
    n_estimators=100,
    learning_rate=0.1,
    max_depth=3,
    random_state=42
)

model.fit(X_train, y_train)
predictions = model.predict(X_test)
```

### Advantages

- Can achieve high predictive performance.
- Learns complex patterns.
- Corrects prediction errors progressively.
- Supports classification and regression.

### Disadvantages

- Sensitive to hyperparameter selection.
- Can overfit if not properly tuned.
- Sequential training can be slower.
- Requires careful parameter selection.

---

## 5. Random Forest vs Gradient Boosting

| Feature | Random Forest | Gradient Boosting |
|---|---|---|
| Technique | Bagging | Boosting |
| Training | Independent trees | Sequential trees |
| Main objective | Reduce variance | Correct prediction errors |
| Overfitting | Generally more resistant | Requires careful tuning |
| Training speed | Often faster | Often slower |
| Complexity | Easier to tune | More sensitive to tuning |

### Key Difference

- Random Forest: Multiple independent decision trees work together.
- Gradient Boosting: Each new tree attempts to correct previous prediction errors.

---

## 6. Model Evaluation

Ensemble models should be compared against baseline models to determine whether they actually improve performance.

For classification, important evaluation metrics include:

| Metric | Explanation |
|---|---|
| Accuracy | Percentage of correct predictions. |
| Precision | Percentage of predicted positives that are actually positive. |
| Recall | Percentage of actual positives correctly identified. |
| F1-score | Harmonic mean of precision and recall. |

### Models to Compare

1. Logistic Regression — Baseline model.
2. Decision Tree — Previous model.
3. Random Forest — Ensemble model.
4. Gradient Boosting — Ensemble model.

All models should use the same training and testing split for a fair comparison.

---

## 7. Overfitting in Ensemble Models

Ensemble models can also overfit training data.

Examples:

- Random Forest: Very deep trees may learn noise.
- Gradient Boosting: Too many boosting stages may learn training-specific patterns.

### Detecting Overfitting

| Situation | Interpretation |
|---|---|
| High training score, low testing score | Possible overfitting |
| Low training score, low testing score | Possible underfitting |
| High and similar training/testing scores | Good generalization |

Comparing training and testing performance helps identify whether a model generalizes well to unseen data.

---

## 8. Hyperparameter Tuning

Hyperparameter tuning involves testing different parameter combinations to improve model performance.

### Random Forest Parameters

- n_estimators: 50, 100, 200
- max_depth: 3, 5, 10, None
- min_samples_split: 2, 5, 10

### Gradient Boosting Parameters

- n_estimators: 50, 100, 200
- learning_rate: 0.01, 0.1, 0.2
- max_depth: 2, 3, 5

The best parameter combination should be selected using validation data or cross-validation, not repeated tuning against the final test set.

---

