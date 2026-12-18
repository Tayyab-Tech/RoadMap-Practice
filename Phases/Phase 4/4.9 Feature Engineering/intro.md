# 4.9 Feature Engineering

## Learning Objective

Learn how to create, select, and transform useful features to improve Machine Learning model performance.

**Learning Outcome:** Document which features improved the model and why.

---

# Part 1: Theory – Feature Engineering

## 1. What is Feature Engineering?

Feature Engineering is the process of creating, modifying, selecting, or transforming input variables (features) to improve a Machine Learning model's performance.

A feature is an individual column in a dataset that provides information to a Machine Learning model.

For example, an e-commerce dataset may contain:

| Customer Age | Purchase Date | Total Amount |
|---|---|---|
| 22 | 2026-01-10 | 5000 |
| 30 | 2026-02-15 | 12000 |
| 25 | 2026-03-20 | 8000 |

We can create additional features:

- Age Group: Young, Adult, Senior.
- Purchase Month: January, February, March.
- Purchase Value Category: Low, Medium, High.

These new features may help the model identify patterns that were not obvious in the original data.

## 2. Main Techniques of Feature Engineering

### A. Feature Creation

Creating new features using existing columns.

Example:

```python
df["Total_Price"] = df["Quantity"] * df["Unit_Price"]

df["Profit"] = df["Revenue"] - df["Cost"]
```

Purpose:
Introduce useful information that helps the model understand relationships in the data.

### B. Feature Transformation

Changing the format or distribution of existing features.

Common transformations:

1. Log Transformation
2. Standardization
3. Normalization
4. Encoding Categorical Variables
5. Binning

Example:

```python
import numpy as np

df["Log_Income"] = np.log1p(df["Income"])
```

Log transformation is useful when numerical features have highly skewed distributions.

### C. Feature Selection

Selecting the most useful features and removing irrelevant or redundant ones.

Common techniques:

- Correlation Analysis
- Variance Threshold
- SelectKBest
- Recursive Feature Elimination (RFE)
- Feature Importance

Example:

```python
from sklearn.feature_selection import SelectKBest, f_classif

selector = SelectKBest(score_func=f_classif, k=10)

X_selected = selector.fit_transform(X_train, y_train)
```

Purpose:

- Reduce unnecessary features.
- Simplify the model.
- Potentially improve performance.
- Reduce computational complexity.

### D. Handling Categorical Features

Machine Learning algorithms generally require numerical input.

We can convert categorical values into numbers using:

- One-Hot Encoding
- Ordinal Encoding
- Label Encoding

Example:

```python
df = pd.get_dummies(
    df,
    columns=["City"],
    dtype=int
)
```

## 3. Important Scikit-Learn Tools

| Tool | Purpose |
|---|---|
| StandardScaler | Standardize numerical features |
| MinMaxScaler | Scale values between a range |
| OneHotEncoder | Encode categorical features |
| PolynomialFeatures | Create polynomial features |
| SelectKBest | Select important features |
| RFE | Recursive feature selection |
| VarianceThreshold | Remove low-variance features |

## 4. Data Leakage

Data leakage occurs when information from outside the training data improperly influences model training.

Example:

Selecting important features using the entire dataset before splitting into training and testing sets can cause data leakage.

Correct approach:

1. Split data into training and testing sets.
2. Fit transformations using training data only.
3. Apply learned transformations to testing data.
4. Evaluate the model on unseen data.

Scikit-Learn pipelines help prevent data leakage.

## 5. How to Measure Feature Improvement?

For classification:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC

For regression:

- MAE
- RMSE
- R²

More features do not always mean better performance.

---

# Part 2: Practical Implementation

## 1. Dataset Information

We used the Breast Cancer Wisconsin dataset from Scikit-Learn.

```python
from sklearn.datasets import load_breast_cancer
import pandas as pd
import numpy as np

data = load_breast_cancer()

X = pd.DataFrame(data.data, columns=data.feature_names)
y = pd.Series(data.target, name="target")
```

Dataset information:

- Dataset: Breast Cancer Wisconsin
- Original features: 30
- Total samples: 569
- Classification problem: Binary Classification
- Target classes: Malignant and Benign

## 2. Train-Test Split

We divided the dataset into training and testing sets.

```python
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(
    X,
    y,
    test_size=0.2,
    random_state=42,
    stratify=y
)
```

Results:

| Dataset | Samples |
|---|---:|
| Training | 455 |
| Testing | 114 |

We used stratification to maintain the target class distribution in both sets.

## 3. Baseline Model

Before feature engineering, we created a baseline Logistic Regression model.

```python
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import (
    accuracy_score,
    precision_score,
    recall_score,
    f1_score,
    roc_auc_score
)

scaler = StandardScaler()

X_train_scaled = scaler.fit_transform(X_train)
X_test_scaled = scaler.transform(X_test)

baseline_model = LogisticRegression(max_iter=5000)

baseline_model.fit(X_train_scaled, y_train)

baseline_predictions = baseline_model.predict(X_test_scaled)

baseline_probabilities = baseline_model.predict_proba(
    X_test_scaled
)[:, 1]
```

### Baseline Results

| Metric | Score |
|---|---:|
| Accuracy | 98.25% |
| Precision | 98.61% |
| Recall | 98.61% |
| F1 Score | 98.61% |
| ROC-AUC | 99.54% |

**Observation:**

The baseline model already achieved excellent performance using the original 30 features.

This gave us a reference point to determine whether feature engineering actually improved the model.

---

# Part 3: Feature Creation

We created four new features by combining existing numerical features.

### Feature 1: Radius-Texture Ratio

```python
X_train_fe["radius_texture_ratio"] = (
    X_train_fe["mean radius"] /
    (X_train_fe["mean texture"] + 1e-8)
)
```

Purpose: Capture the relationship between mean radius and mean texture.

### Feature 2: Area-Perimeter Ratio

```python
X_train_fe["area_perimeter_ratio"] = (
    X_train_fe["mean area"] /
    (X_train_fe["mean perimeter"] + 1e-8)
)
```

Purpose: Represent the relationship between area and perimeter.

### Feature 3: Compactness-Concavity Ratio

```python
X_train_fe["compactness_concavity_ratio"] = (
    X_train_fe["mean compactness"] /
    (X_train_fe["mean concavity"] + 1e-8)
)
```

Purpose: Capture the relationship between compactness and concavity.

### Feature 4: Radius-Area Interaction

```python
X_train_fe["radius_area_interaction"] = (
    X_train_fe["mean radius"] *
    X_train_fe["mean area"]
)
```

Purpose: Capture the combined effect of radius and area.

The same transformations were applied separately to the testing dataset.

### Feature Creation Results

| Description | Features |
|---|---:|
| Original | 30 |
| Newly Created | 4 |
| Total | 34 |

The engineered training dataset shape became:

**(455, 34)**

## 4. Feature Engineering Model

We applied StandardScaler and trained another Logistic Regression model using the 34 features.

```python
scaler_fe = StandardScaler()

X_train_fe_scaled = scaler_fe.fit_transform(X_train_fe)
X_test_fe_scaled = scaler_fe.transform(X_test_fe)

fe_model = LogisticRegression(max_iter=5000)

fe_model.fit(X_train_fe_scaled, y_train)

fe_predictions = fe_model.predict(X_test_fe_scaled)

fe_probabilities = fe_model.predict_proba(
    X_test_fe_scaled
)[:, 1]
```

### Feature Engineering Results

| Metric | Score |
|---|---:|
| Accuracy | 97.37% |
| Precision | 98.59% |
| Recall | 97.22% |
| F1 Score | 97.90% |
| ROC-AUC | 99.50% |

**Observation:**

Adding four new features did not improve model performance.

Accuracy decreased from 98.25% to 97.37%.

Possible reasons:

- Some engineered features contained redundant information.
- The new features may have introduced noise.
- The ratio feature involving concavity produced very large values when concavity was zero.
- The original features already contained sufficient predictive information.

---

# Part 4: Feature Selection

We used SelectKBest with the ANOVA F-test to select the top 15 features.

```python
from sklearn.feature_selection import SelectKBest, f_classif

selector = SelectKBest(score_func=f_classif, k=15)

X_train_selected = selector.fit_transform(X_train, y_train)

X_test_selected = selector.transform(X_test)

selected_features = X_train.columns[
    selector.get_support()
]

print("Selected Features:")
print(selected_features.tolist())
```

We fitted the feature selector only on the training dataset to prevent data leakage.

### Feature Selection Results

| Dataset | Features |
|---|---:|
| Original | 30 |
| Selected | 15 |

Training shape: (455, 15)

Testing shape: (114, 15)

## 5. Train Model with Selected Features

```python
scaler_selected = StandardScaler()

X_train_selected_scaled = scaler_selected.fit_transform(
    X_train_selected
)

X_test_selected_scaled = scaler_selected.transform(
    X_test_selected
)

selected_model = LogisticRegression(max_iter=5000)

selected_model.fit(X_train_selected_scaled, y_train)

selected_predictions = selected_model.predict(
    X_test_selected_scaled
)

selected_probabilities = selected_model.predict_proba(
    X_test_selected_scaled
)[:, 1]
```

### Feature Selection Results

| Metric | Score |
|---|---:|
| Accuracy | 96.49% |
| Precision | 97.22% |
| Recall | 97.22% |
| F1 Score | 97.22% |
| ROC-AUC | 99.14% |

**Observation:**

Reducing the feature count from 30 to 15 also reduced model performance.

This suggests that some of the removed features contained useful predictive information.

---

# Part 5: Final Model Comparison

We compared all three Logistic Regression models.

| Metric | Baseline (30) | Engineered (34) | Selected (15) |
|---|---:|---:|---:|
| Accuracy | 98.25% | 97.37% | 96.49% |
| Precision | 98.61% | 98.59% | 97.22% |
| Recall | 98.61% | 97.22% | 97.22% |
| F1 Score | 98.61% | 97.90% | 97.22% |
| ROC-AUC | 99.54% | 99.50% | 99.14% |

## Performance Analysis

### Baseline Model

- Achieved the highest accuracy.
- Achieved the highest precision.
- Achieved the highest recall.
- Achieved the highest F1-score.
- Achieved the highest ROC-AUC.

### Feature Engineering Model

- Added four new features.
- Increased dimensionality from 30 to 34.
- Did not improve any evaluation metric.
- Produced slightly lower performance.

### Feature Selection Model

- Reduced features from 30 to 15.
- Reduced dimensionality.
- Did not improve model performance.
- Lost some useful predictive information.

---

# Part 6: What Did We Learn?

## 1. Feature Creation

Creating new features can introduce additional information, but poorly designed or redundant features can negatively affect performance.

## 2. Feature Transformation

Transformations can make data more suitable for Machine Learning algorithms.

## 3. Feature Selection

Removing unnecessary features can simplify models, but removing useful features may reduce predictive performance.

## 4. Data Leakage Prevention

Feature selection and transformations must be fitted using training data only.

## 5. Model Evaluation

Always compare the results of feature engineering against a baseline model.

A model with more features is not necessarily a better model.

---

# Part 7: Final Conclusion

In this experiment, we worked with the Breast Cancer Wisconsin dataset and trained three Logistic Regression models.

1. Baseline Model: 30 original features.
2. Feature Engineering Model: 34 features, including four newly created features.
3. Feature Selection Model: 15 selected features.

The baseline model performed best across all five evaluation metrics.

Therefore, in this particular experiment, feature creation and feature selection did not improve predictive performance.

This does not mean feature engineering is useless. It demonstrates that feature engineering must be guided by domain knowledge and validated through experiments.

**Important:** These results are based on one train-test split. Cross-validation would provide stronger evidence about whether the observed differences generalize.

## Final Learning Outcome

- [x] Understand feature engineering.
- [x] Create new features from existing columns.
- [x] Apply numerical transformations through StandardScaler.
- [x] Understand categorical encoding.
- [x] Perform feature selection using SelectKBest.
- [x] Understand data leakage prevention.
- [x] Train and compare three models.
- [x] Evaluate models using five classification metrics.
- [x] Document which techniques improved performance and why.

**Final Achievement:** Completed Feature Engineering and Feature Selection experiments with documented results and model comparisons.

---

**Next Topic:** 4.10 Unsupervised Learning – Learn clustering, K-Means and dimensionality reduction.