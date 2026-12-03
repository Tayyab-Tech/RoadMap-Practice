# Binary Classification Project — Logistic Regression

## Requirements
- Python 3.9+
- NumPy
- pandas
- scikit-learn

## Setup
```bash
python -m venv venv
```

Activate the environment:

Windows:
```bash
venv\Scripts\activate
```

macOS/Linux:
```bash
source venv/bin/activate
```

Install dependencies:
```bash
pip install -r requirements.txt
```

## Run
```bash
python main.py
```

## Workflow
1. Generate a reproducible synthetic binary classification dataset.
2. Impute missing numerical and categorical values.
3. Scale numerical features and one-hot encode categorical features.
4. Split data into 70% training, 15% validation, and 15% testing.
5. Train Logistic Regression.
6. Generate class-1 probabilities with `predict_proba`.
7. Select the threshold with the highest validation F1-score.
8. Compare threshold 0.50 and the tuned threshold on the test set.

## Output files
- `binary_classification_dataset.csv`: generated dataset.
- `threshold_tuning_results.csv`: validation threshold search.
- `model_comparison.csv`: test-set comparison.
- `test_predictions.csv`: test labels, probabilities, and predictions.

## Threshold selection
The threshold is selected using validation data, not test data. The default threshold is 0.50. The tuned threshold maximizes validation F1-score, balancing precision and recall. The final comparison is performed on the untouched test set.

The threshold that maximizes F1 is not universally best. In a real application, choose a metric and threshold based on the relative cost of false positives and false negatives.
