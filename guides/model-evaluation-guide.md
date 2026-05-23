# Model Evaluation Guide

Model evaluation helps determine whether a machine learning model is useful.

## Classification Metrics

### Accuracy

Accuracy measures the percentage of correct predictions.

Good for:

- Balanced datasets
- Simple beginner projects

Limitation:

- Can be misleading with imbalanced data

### Precision

Precision answers:

```text
When the model predicts positive, how often is it correct?
```

### Recall

Recall answers:

```text
Out of all actual positive cases, how many did the model find?
```

### F1-Score

F1-score balances precision and recall.

## Regression Metrics

### MAE

Mean Absolute Error measures average absolute error.

### MSE

Mean Squared Error gives larger penalty to bigger errors.

### RMSE

Root Mean Squared Error is easier to interpret because it is in the target unit.

## Evaluation Questions

- Is the model tested on unseen data?
- Is the dataset balanced?
- Is the model overfitting?
- Does the metric match the project goal?
- Are sample predictions reasonable?

## My Rule

Do not only say the accuracy. Explain what the result means.
