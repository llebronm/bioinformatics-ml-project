# Nested Cross-Validation (Nested CV)

## Overview

Nested Cross-Validation (Nested CV) is a model evaluation strategy that uses two nested cross-validation loops to obtain a more reliable estimate of a machine learning model's generalization performance.

It is particularly useful in bioinformatics, where datasets often contain a high number of features (e.g., genes or proteins) but a relatively small number of samples, increasing the risk of overfitting.

## Structure

Nested CV consists of two independent loops:

- **Outer loop (Model Evaluation):** Estimates the model's generalization performance using different train/test splits.
- **Inner loop (Hyperparameter Optimization):** Searches for the optimal hyperparameters using only the training data provided by the outer loop.

## Workflow

1. **Outer split:** Divide the dataset into training and test folds.
2. **Inner cross-validation:** Further split the outer training set to evaluate different model configurations.
3. **Hyperparameter selection:** Select the configuration that achieves the best performance during the inner cross-validation.
4. **Model training:** Retrain the model using the entire outer training set and the selected hyperparameters.
5. **Model evaluation:** Evaluate the trained model on the untouched outer test fold.
6. **Iteration:** Repeat the process across all outer folds.
7. **Final estimation:** Aggregate the performance metrics across outer folds (e.g., mean accuracy, F1-score, or ROC-AUC).

## Advantages

- **Reduced selection bias:** Separates hyperparameter optimization from model evaluation.
- **Better generalization estimates:** Provides a more reliable assessment of performance on unseen data.
- **Overfitting control:** Reduces the risk of selecting a model that performs well only because of specific data partitions.
- **Leakage prevention:** Ensures that model selection and preprocessing are performed without accessing the outer test data.

## Considerations in Bioinformatics

Feature selection, data normalization, and other preprocessing operations must be performed within the cross-validation pipeline to prevent data leakage.

When working with multiple samples from the same patient, group-aware splitting strategies should be considered to ensure that samples from the same individual are never distributed across training and test sets.

## Summary

Nested Cross-Validation provides a robust framework for model selection and performance estimation by separating hyperparameter optimization (inner loop) from model evaluation (outer loop). This separation is especially important when working with high-dimensional, small-sample datasets commonly found in bioinformatics.