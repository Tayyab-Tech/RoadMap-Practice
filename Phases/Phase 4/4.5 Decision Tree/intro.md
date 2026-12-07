# Introduction

A Decision Tree is a supervised machine learning algorithm used for classification and regression problems.

It makes predictions by learning a series of questions and conditions from training data. Each decision splits the data into smaller groups until the model reaches a final prediction.

## 1. What is a Decision Tree?

A Decision Tree is a supervised learning algorithm that makes predictions through a tree-like structure of decisions.

It is used for two main tasks:

1. **Classification:** Predicting categories, such as whether a customer will purchase a product.
2. **Regression:** Predicting numerical values, such as house prices or sales revenue.

### Example

A customer purchase prediction model might ask:

- Is the customer's income greater than 50,000?
- Is the customer older than 25?
- Has the customer purchased before?

Based on the answers, the model predicts whether the customer will purchase a product.

---

## 2. Structure of a Decision Tree

A Decision Tree consists of four important components.

| Component | Explanation |
|---|---|
| Root Node | The first decision or question in the tree. |
| Decision Node | A node that contains another condition. |
| Branch | The connection representing an outcome of a decision. |
| Leaf Node | The final prediction of the tree. |

### Example

```text
          Income > 50000?
             /       \
           Yes        No
           /           \
     Age > 25?       No Purchase
       /    \
     Yes    No
      |      |
   Purchase No Purchase
```

---

## 3. How Does a Decision Tree Choose Splits?

A Decision Tree does not randomly select conditions. It evaluates possible splits and chooses those that improve the separation of classes or reduce prediction error.

Two important classification splitting criteria are:

### 3.1 Gini Impurity

Gini Impurity measures how mixed the classes are within a group.

Formula:

Gini = 1 - Sum(p_i²)

Where:
- p_i = Proportion of observations belonging to class i.

Example:

Suppose a group contains:
- 5 customers who purchased.
- 5 customers who did not purchase.

Gini = 1 - (0.5² + 0.5²)

Gini = 0.5

A Gini score of 0 means the group is completely pure.

### 3.2 Entropy

Entropy measures uncertainty or disorder within a dataset.

Formula:

Entropy = -Sum(p_i * log2(p_i))

Lower entropy indicates less uncertainty.

Decision Trees use entropy to evaluate how effectively a split separates different classes.

---

## 4. Building a Decision Tree Using Python

We use Scikit-learn to build a Decision Tree Classifier.

### Step 1: Install Libraries

```bash
pip install pandas numpy matplotlib scikit-learn
```

### Step 2: Import Libraries

```python
import pandas as pd
import matplotlib.pyplot as plt

from sklearn.tree import DecisionTreeClassifier
from sklearn.model_selection import train_test_split
from sklearn.metrics import accuracy_score, classification_report
from sklearn.tree import plot_tree
```

### Step 3: Create a Dataset

```python
data = {
    "age": [22, 25, 47, 52, 46, 56, 23, 35, 48, 60,
            28, 33, 42, 50, 29, 55, 38, 45, 31, 62],

    "income": [25000, 30000, 65000, 80000, 70000,
               90000, 28000, 45000, 75000, 95000,
               35000, 40000, 60000, 85000, 32000,
               92000, 55000, 72000, 42000, 98000],

    "previous_purchase": [0, 0, 1, 1, 1, 1, 0, 0, 1, 1,
                          0, 0, 1, 1, 0, 1, 0, 1, 0, 1],

    "purchase": [0, 0, 1, 1, 1, 1, 0, 0, 1, 1,
                 0, 0, 1, 1, 0, 1, 0, 1, 0, 1]
}

df = pd.DataFrame(data)

print(df.head())
```

### Step 4: Separate Features and Target

```python
X = df[["age", "income", "previous_purchase"]]

y = df["purchase"]
```

- X contains input features.
- y contains the target variable.

### Step 5: Split the Dataset

```python
X_train, X_test, y_train, y_test = train_test_split(
    X,
    y,
    test_size=0.25,
    random_state=42,
    stratify=y
)
```

The training dataset is used to train the model, while the testing dataset evaluates its performance on unseen observations.

### Step 6: Train the Model

```python
model = DecisionTreeClassifier(
    criterion="gini",
    max_depth=3,
    random_state=42
)

model.fit(X_train, y_train)
```

### Step 7: Make Predictions

```python
predictions = model.predict(X_test)

print("Predictions:", predictions)
print("Actual:", y_test.values)
```

### Step 8: Evaluate the Model

```python
accuracy = accuracy_score(y_test, predictions)

print("Accuracy:", accuracy)

print(classification_report(y_test, predictions))
```

---

## 5. Visualizing a Decision Tree

Visualization helps us understand how a trained model makes decisions.

```python
plt.figure(figsize=(16, 9))

plot_tree(
    model,
    feature_names=X.columns,
    class_names=["No Purchase", "Purchase"],
    filled=True,
    rounded=True,
    fontsize=10
)

plt.title("Customer Purchase Decision Tree")

plt.show()
```

### Understanding the Visualization

| Term | Explanation |
|---|---|
| Feature Condition | The condition used to split the data. |
| Gini | Measures class impurity. |
| Samples | Number of training observations reaching a node. |
| Value | Number of observations belonging to each class. |
| Class | Predicted class at the node. |

---

## 6. Overfitting in Decision Trees

Overfitting occurs when a model learns the training data too closely, including noise and unnecessary patterns.

An overfitted model performs very well on training data but poorly on unseen testing data.

### Example

| Model | Training Accuracy | Testing Accuracy |
|---|---:|---:|
| Tree A | 100% | 65% |
| Tree B | 90% | 85% |

Tree A has memorized the training data and does not generalize well.

Tree B performs better on unseen data.

### 6.1 Controlling Overfitting

Scikit-learn provides several parameters to control Decision Tree complexity.

| Parameter | Purpose |
|---|---|
| max_depth | Limits the maximum depth of the tree. |
| min_samples_split | Minimum number of samples required to split a node. |
| min_samples_leaf | Minimum number of samples required in a leaf node. |
| max_leaf_nodes | Limits the maximum number of leaf nodes. |
| ccp_alpha | Controls cost-complexity pruning. |

Example:

```python
model = DecisionTreeClassifier(
    max_depth=4,
    min_samples_split=5,
    min_samples_leaf=2,
    random_state=42
)
```

These parameters help prevent the tree from becoming unnecessarily complex.

---

## 7. Comparing Different Tree Depths

We can experiment with different maximum depths to understand their effect on model performance.

```python
depths = [1, 2, 3, 4, 5, 10, None]

for depth in depths:

    tree = DecisionTreeClassifier(
        max_depth=depth,
        random_state=42
    )

    tree.fit(X_train, y_train)

    train_accuracy = tree.score(X_train, y_train)
    test_accuracy = tree.score(X_test, y_test)

    print(
        f"Depth: {depth}, "
        f"Train: {train_accuracy:.2f}, "
        f"Test: {test_accuracy:.2f}"
    )
```

### What to Observe

- Shallow trees may underfit the data.
- Deep trees may overfit the training data.
- A good tree should perform well on unseen data.
- Increasing tree depth does not always improve model performance.

The best tree should be selected using validation data or cross-validation rather than repeatedly choosing parameters based on the test set.

---

## 8. Practice Tasks

### Task 1: Basic Decision Tree

Create a dataset containing at least 30 customer records.

Required features:
- Age
- Income
- Previous Purchases
- Purchase (0 or 1)

Train a Decision Tree Classifier and make predictions.

### Task 2: Tree Visualization

Visualize your trained Decision Tree.

Explain:
- Root Node
- Decision Nodes
- Branches
- Leaf Nodes
- Gini Impurity

### Task 3: Overfitting Experiment

Train three Decision Trees using:

- max_depth=2
- max_depth=5
- max_depth=None

Compare training and testing accuracy.

Explain which model generalizes better.

### Task 4: Overfitting Control

Experiment with:

- min_samples_split
- min_samples_leaf
- ccp_alpha

Determine how these parameters affect tree complexity and model performance.


