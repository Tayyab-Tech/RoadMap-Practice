# 4.8 Validation & Tuning

## Introduction

Validation and tuning are important steps in machine learning that help improve model performance and ensure that a model generalizes well to unseen data.

In this lesson, we learn:

- Cross-Validation
- K-Fold Cross-Validation
- Hyperparameter Tuning
- Grid Search
- Random Search
- Learning Curves
- Overfitting and Underfitting
- Preventing Test Set Contamination

**Required Outcome:** Tune a machine learning model without contaminating the test set.

---

## 1. Model Validation

Model validation is the process of evaluating how well a machine learning model performs on data that it has not seen during training.

A dataset is commonly divided into three parts:

| Dataset | Purpose | Typical Percentage |
|---|---|---:|
| Training Set | Train the model | 70% |
| Validation Set | Tune and compare models | 15% |
| Test Set | Final model evaluation | 15% |

### Why is Validation Important?

- Measures model generalization.
- Helps identify overfitting and underfitting.
- Helps compare different models.
- Supports hyperparameter selection.
- Prevents relying only on training performance.

**Important:** Never use the test set for hyperparameter tuning. Keep it separate until the final evaluation.

---

## 2. Cross-Validation

Cross-validation is a model evaluation technique that divides training data into multiple subsets to evaluate model performance more reliably.

### K-Fold Cross-Validation

In K-Fold Cross-Validation:

1. Divide the training dataset into K equal-sized folds.
2. Select one fold for validation.
3. Use the remaining K-1 folds for training.
4. Repeat until every fold has been used for validation.
5. Calculate the average validation score.

### Example: 5-Fold Cross-Validation

| Fold | Accuracy |
|---|---:|
| Fold 1 | 85% |
| Fold 2 | 88% |
| Fold 3 | 86% |
| Fold 4 | 90% |
| Fold 5 | 87% |
| Average | 87.2% |

### Formula

Average Cross-Validation Score:

Average Score = (Score 1 + Score 2 + ... + Score K) / K

### Advantages

- Uses different portions of data for training and validation.
- Provides a more reliable performance estimate.
- Helps detect unstable model performance.
- Makes better use of limited training data.

### Disadvantages

- Requires training the model multiple times.
- Can be computationally expensive.
- Requires careful selection of the cross-validation strategy.

---

## 3. Hyperparameter Tuning

Hyperparameters are settings that are defined before training a machine learning model.

They control how a model learns.

### Examples

| Model | Hyperparameters |
|---|---|
| Decision Tree | max_depth, min_samples_split |
| Random Forest | n_estimators, max_depth |
| Logistic Regression | C |
| KNN | n_neighbors |
| SVM | C, kernel, gamma |

### Why is Hyperparameter Tuning Important?

- Improves model performance.
- Helps control overfitting.
- Helps find suitable model configurations.
- Improves generalization to unseen data.

The objective is to find hyperparameters that provide the best validation performance.

---

## 4. Grid Search

Grid Search is a hyperparameter tuning technique that tests every possible combination of specified hyperparameter values.

### Example

Suppose we want to tune a Random Forest model.

```python
param_grid = {
    "n_estimators": [50, 100, 200],
    "max_depth": [3, 5, 10]
}
```

Grid Search tests:

- 50 trees with depth 3.
- 50 trees with depth 5.
- 50 trees with depth 10.
- 100 trees with depth 3.
- And all remaining combinations.

Total combinations:

3 × 3 = 9

With 5-fold cross-validation, the model is trained and validated 45 times.

### Implementation

```python
from sklearn.model_selection import GridSearchCV
from sklearn.ensemble import RandomForestClassifier

model = RandomForestClassifier(random_state=42)

params = {
    "n_estimators": [50, 100, 200],
    "max_depth": [3, 5, 10]
}

grid = GridSearchCV(
    model,
    params,
    cv=5,
    scoring="accuracy",
    n_jobs=-1
)

grid.fit(X_train, y_train)

print(grid.best_params_)
print(grid.best_score_)
```

### Important Attributes

- `best_params_`: Returns the best hyperparameter combination.
- `best_score_`: Returns the best average cross-validation score.
- `best_estimator_`: Returns the model with the best parameters.

---

## 5. Random Search

Random Search is a hyperparameter tuning technique that randomly selects combinations from specified hyperparameter ranges.

Unlike Grid Search, it does not test every possible combination.

### Implementation

```python
from sklearn.model_selection import RandomizedSearchCV
from sklearn.ensemble import RandomForestClassifier

model = RandomForestClassifier(random_state=42)

params = {
    "n_estimators": [50, 100, 200, 300, 500],
    "max_depth": [3, 5, 10, 15, 20, None],
    "min_samples_split": [2, 5, 10],
    "min_samples_leaf": [1, 2, 4]
}

random_search = RandomizedSearchCV(
    model,
    params,
    n_iter=20,
    cv=5,
    scoring="accuracy",
    random_state=42,
    n_jobs=-1
)

random_search.fit(X_train, y_train)

print(random_search.best_params_)
print(random_search.best_score_)
```

### Important Parameters

- `n_iter`: Number of randomly selected combinations.
- `cv`: Number of cross-validation folds.
- `scoring`: Evaluation metric.
- `random_state`: Ensures reproducibility.
- `n_jobs`: Controls parallel processing.

---

## 6. Grid Search vs Random Search

| Feature | Grid Search | Random Search |
|---|---|---|
| Selection | Every specified combination | Random combinations |
| Speed | Can be slower | Often faster |
| Search Coverage | Exhaustive within specified grid | Samples the search space |
| Best For | Small search spaces | Large search spaces |
| Computational Cost | Can be high | Controlled using n_iter |

### When to Use Grid Search?

Use Grid Search when:

- The hyperparameter search space is small.
- You want to test every specified combination.
- Computational resources are sufficient.

### When to Use Random Search?

Use Random Search when:

- The search space is large.
- You have limited computational resources.
- You want to explore many possible parameter values efficiently.

---

## 7. Learning Curves

Learning curves are graphical representations that show how model performance changes as the amount of training data increases.

They help identify:

- Overfitting
- Underfitting
- Good model generalization

### Three Common Situations

#### A. Underfitting

Underfitting happens when a model is too simple to learn the underlying patterns in the training data.

Characteristics:

- Low training accuracy.
- Low validation accuracy.
- Model performs poorly on both datasets.

Possible solutions:

- Use a more complex model.
- Add useful features.
- Reduce excessive regularization.

#### B. Overfitting

Overfitting happens when a model learns the training data too closely, including noise and unnecessary patterns.

Characteristics:

- High training accuracy.
- Lower validation accuracy.
- Noticeable gap between training and validation performance.

Possible solutions:

- Reduce model complexity.
- Increase regularization.
- Collect more training data.
- Use feature selection.

#### C. Good Fit

A model has a good fit when it performs well on both training and validation data.

Characteristics:

- High training accuracy.
- High validation accuracy.
- Small performance gap.

### Learning Curve Implementation

```python
import matplotlib.pyplot as plt

from sklearn.model_selection import learning_curve
from sklearn.ensemble import RandomForestClassifier

model = RandomForestClassifier(
    n_estimators=100,
    random_state=42
)

train_sizes, train_scores, validation_scores = learning_curve(
    model,
    X_train,
    y_train,
    cv=5,
    scoring="accuracy",
    train_sizes=[0.1, 0.3, 0.5, 0.7, 1.0],
    n_jobs=-1
)

plt.plot(train_sizes, train_scores.mean(axis=1), label="Training Score")
plt.plot(train_sizes, validation_scores.mean(axis=1), label="Validation Score")

plt.xlabel("Training Examples")
plt.ylabel("Accuracy")
plt.title("Learning Curves")
plt.legend()
plt.grid()
plt.show()
```

---

## 8. Preventing Test Set Contamination

Test set contamination happens when information from the test dataset influences model training, preprocessing, hyperparameter selection, or other model-development decisions.

This makes final performance estimates less reliable.

### Correct Workflow

1. Split the complete dataset into training and testing sets.
2. Keep the test set untouched.
3. Train baseline models using training data.
4. Perform cross-validation on training data.
5. Apply Grid Search or Random Search using training data.
6. Select the best model.
7. Evaluate the selected model on the test set.
8. Report final test performance.

### Example

```python
from sklearn.model_selection import train_test_split, GridSearchCV
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import accuracy_score

# Split dataset
X_train, X_test, y_train, y_test = train_test_split(
    X,
    y,
    test_size=0.2,
    random_state=42,
    stratify=y
)

# Define model
model = RandomForestClassifier(random_state=42)

# Hyperparameters
params = {
    "n_estimators": [50, 100, 200],
    "max_depth": [5, 10, None]
}

# Tune using training data only
grid = GridSearchCV(
    model,
    params,
    cv=5,
    scoring="accuracy",
    n_jobs=-1
)

grid.fit(X_train, y_train)

# Select best model
best_model = grid.best_estimator_

# Final evaluation on untouched test data
predictions = best_model.predict(X_test)

print("Best Parameters:", grid.best_params_)
print("Test Accuracy:", accuracy_score(y_test, predictions))
```

### Important Rule

The test dataset must not be used during:

- Model training.
- Hyperparameter tuning.
- Cross-validation.
- Feature selection.
- Preprocessing parameter estimation.

For preprocessing, use a Scikit-learn Pipeline so that transformations are fitted separately within each training fold.

---

# 9. Practical Project: Breast Cancer Classification

## Dataset Information

Dataset: Breast Cancer Wisconsin

Source: Scikit-learn built-in dataset.

Dataset characteristics:

- Total Samples: 569
- Features: 30
- Classes: 2
- Problem Type: Binary Classification

## Practical Steps

1. Import machine learning libraries.
2. Load and explore the dataset.
3. Split data into training and testing sets.
4. Train a baseline Random Forest model.
5. Perform 5-fold cross-validation.
6. Apply Grid Search.
7. Apply Random Search.
8. Compare tuning results.
9. Generate learning curves.
10. Evaluate the tuned model on the untouched test set.
11. Compare baseline and tuned model performance.

## Practical Results

### Baseline Model

- Model: Random Forest Classifier
- Test Accuracy: 95.61%

### Cross-Validation

- Method: 5-Fold Cross-Validation
- Average Accuracy: 95.38%
- Standard Deviation: 2.35%

### Grid Search

Best Parameters:

- max_depth: 10
- min_samples_leaf: 1
- min_samples_split: 2
- n_estimators: 200

Best CV Accuracy: 96.04%

### Random Search

Best Parameters:

- max_depth: None
- min_samples_leaf: 1
- min_samples_split: 2
- n_estimators: 200

Best CV Accuracy: 96.04%

### Final Test Evaluation

- Baseline Test Accuracy: 95.61%
- Tuned Test Accuracy: 95.61%
- Correct Predictions: 109
- Incorrect Predictions: 5
- Accuracy Improvement: 0 percentage points

### Confusion Matrix

| | Predicted 0 | Predicted 1 |
|---|---:|---:|
| Actual 0 | 39 | 3 |
| Actual 1 | 2 | 70 |

### Classification Report

| Class | Precision | Recall | F1-Score |
|---|---:|---:|---:|
| 0 | 0.95 | 0.93 | 0.94 |
| 1 | 0.96 | 0.97 | 0.97 |

---

## 10. Learning Curve Analysis

### Observations

- Training accuracy remained approximately 100%.
- Validation accuracy ranged between 94% and 96%.
- Validation accuracy generally improved as training data increased.
- A noticeable gap existed between training and validation performance.

### Conclusion

The learning curve demonstrates signs of overfitting because the model achieved perfect training accuracy while validation accuracy remained lower.

However, validation performance was relatively strong.

Increasing training data and controlling model complexity may help improve generalization.

---

## 11. Key Learnings

After completing this lesson, I understand:

- How model validation works.
- How K-Fold Cross-Validation evaluates models.
- What hyperparameters are.
- How Grid Search finds the best parameter combination.
- How Random Search explores hyperparameter spaces.
- How to interpret learning curves.
- How to identify overfitting and underfitting.
- How to compare baseline and tuned models.
- Why the test dataset must remain untouched during model development.

---

## 12. Practice Tasks

1. Perform 5-fold cross-validation on a Logistic Regression model.
2. Apply Grid Search to a Decision Tree classifier.
3. Apply Random Search to a Random Forest classifier.
4. Compare the results of Grid Search and Random Search.
5. Generate learning curves for a Decision Tree.
6. Identify overfitting and underfitting from learning curves.
7. Experiment with different max_depth values.
8. Compare baseline and tuned model performance.
9. Explain why test set contamination is dangerous.
10. Write a short report explaining which model performed best and why.

---

## 13. Required Evidence

The following files should be saved in the project folder:

```text
4.8 Validation & Tuning/
│
├── validation_tuning.ipynb
│
├── learning_curves.png
│
└── results.md
```

### Completion Criteria

- [x] Dataset loaded and explored.
- [x] Training and testing data separated.
- [x] Baseline model trained.
- [x] Cross-validation performed.
- [x] Grid Search completed.
- [x] Random Search completed.
- [x] Learning curves generated and interpreted.
- [x] Final test evaluation completed.
- [x] Test set kept separate during tuning.

---

## Final Outcome

Successfully completed model validation and hyperparameter tuning using Scikit-learn.

I can now evaluate machine learning models using cross-validation, optimize hyperparameters using Grid Search and Random Search, interpret learning curves, identify overfitting, and evaluate the final model without contaminating the test set.