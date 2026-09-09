# Network Intrusion Detection System

A machine learning and deep learning pipeline for detecting network intrusions using the **UNSW-NB15** dataset. The project benchmarks multiple classical ML, deep learning, and ensemble models to distinguish normal traffic from attack traffic.

## Overview

This notebook builds an end-to-end binary classification pipeline (normal vs. attack) and compares model performance across accuracy, precision, recall, and F1-score to identify the best-performing approach.

## Dataset

- **Source:** `UNSW_NB15_training-set.csv`
- **Preprocessing:**
  - Null and duplicate rows removed
  - Dropped non-informative/leakage columns: `id`, `proto`, `service`, `state`, `attack_cat`
  - Target: `label` (binary — normal vs. attack)

## Feature Selection

- Used `SelectKBest` with the `chi2` scoring function to select the top 15 features.
- Selected features: `sbytes`, `dbytes`, `rate`, `sload`, `dload`, `sinpkt`, `dinpkt`, `sjit`, `djit`, `swin`, `stcpb`, `dtcpb`, `dwin`, `dmean`, `response_body_len`
- Processed dataset saved to `dataset/processed.csv`

## Handling Class Imbalance

- **SMOTE** (Synthetic Minority Over-sampling Technique) applied to balance the classes before training.

## Models Trained

| Category | Models |
|---|---|
| Deep Learning | CNN (Conv1D), DNN, Neural Network (ANN) |
| Classical ML | Random Forest, Decision Tree, LightGBM |
| Ensemble | Bagging Classifier, Stacking Classifier (RF + LightGBM + DT, with Bagging as final estimator), Voting Classifier (AdaBoost + Bagging RF + XGBoost, soft voting) |

The **Stacking Classifier** is treated as the "proposed" model in the comparison.

## Evaluation

Each model is evaluated using:
- Accuracy
- Precision (weighted)
- Recall (weighted)
- F1-score (macro)
- Confusion matrix

Results are compiled into a comparison table and visualized with bar plots across all four metrics.

## Artifacts Saved

- `models/scaler.pkl` — fitted `StandardScaler` for feature scaling
- `models/model.sav` — final trained model (Voting Classifier), saved via `joblib`

## Requirements
