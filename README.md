# Network Intrusion Detection System using Machine Learning

## Overview

This project builds a machine learning-based Network Intrusion Detection System (NIDS) using the NSL-KDD cybersecurity dataset.

The system analyzes network traffic features and predicts whether a connection is:

- Normal traffic
- Intrusion / malicious activity

The project follows a real-world ML engineering workflow including:

- data preprocessing
- exploratory data analysis
- feature engineering
- model training
- threshold tuning
- ROC-AUC evaluation
- PCA visualization
- inference pipeline development

---

# Dataset

Dataset used:

NSL-KDD Dataset

The dataset contains simulated network traffic records with multiple connection-based features such as:

- protocol type
- service
- byte counts
- login activity
- traffic statistics
- error rates

Target labels were converted into binary classes:

- 0 → Normal Traffic
- 1 → Intrusion Detected

---

# Project Structure

```text
network-intrusion-detection/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   └── 01_data_understanding.ipynb
│
├── src/
│   ├── preprocessing.py
│   ├── train.py
│   ├── predict.py
│
├── models/
│   ├── random_forest_model.pkl
│   ├── scaler.pkl
│   └── feature_names.pkl
│
├── reports/
├── requirements.txt
└── README.md

# Visualizations

## ROC Curve

![ROC Curve](reports/figures/roc_curve.png)

---

## Confusion Matrix

![Confusion Matrix](reports/figures/confusion_matrix.png)

---

## PCA Visualization

![PCA Visualization](reports/figures/pca_visualization.png)

---

## Feature Importance

![Feature Importance](reports/figures/feature_importance.png)