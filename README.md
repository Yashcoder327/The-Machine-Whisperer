# The Machine Whisperer

**Cost-Sensitive Predictive Maintenance using Machine Learning**

## Overview

An industrial predictive maintenance project focused on identifying critical machine failures using historical telemetry data while minimising the financial impact of incorrect predictions.

Developed as part of **Section A – Task 1: The Machine Whisperer** for the IIT Kanpur Consulting Group (ICG) Secretary Recruitment.

## Problem Statement

Industrial machines generate telemetry data through numerous sensors. The objective is to predict whether a machine will experience a `critical_system_fault` based on its historical sensor readings.

However, not all prediction errors carry the same consequences. The financial cost of a missed fault or an unnecessary shutdown varies depending on the machine's risk tier.

The objective is therefore to build a machine learning model that minimises the total financial cost of prediction errors rather than simply maximising classification accuracy.

### Financial Cost Matrix

| Machine Tier | False Negative | False Positive |
|---|---:|---:|
| Tier 1 | $500,000 | $1,000 |
| Tier 2 | $100,000 | $5,000 |
| Tier 3 | $20,000 | $15,000 |

## Dataset

The dataset consists of **30,000 machine records** and 189 columns, including:

- 186 telemetry sensor features.
- Machine capacity (`capacity_bytes`).
- Machine tier (`Machine_Tier`).
- Target variable (`critical_system_fault`).

The target variable is highly imbalanced:

- No critical fault: 29,055 records
- Critical fault: 945 records

## Methodology

### 1. Exploratory Data Analysis

- Examined dataset dimensions, data types and missing values.
- Analysed the distribution of the target variable.
- Identified completely and partially missing sensor columns.

### 2. Data Preprocessing

- Removed sensor columns containing entirely null values.
- Imputed remaining missing values using column-wise median imputation.
- Encoded machine tiers numerically:
  - Tier 1 → 1
  - Tier 2 → 2
  - Tier 3 → 3

### 3. Model Development

Implemented a **Random Forest Classifier** with:

- 200 decision trees (`n_estimators=200`).
- Balanced class weights to address class imbalance.
- Random state of 42 for reproducibility.
- 80:20 stratified train-test split.

### 4. Cost-Sensitive Threshold Optimisation

Instead of applying a universal classification threshold, different probability thresholds were assigned to each machine tier.

| Machine Tier | Probability Threshold |
|---|---:|
| Tier 1 | 0.10 |
| Tier 2 | 0.20 |
| Tier 3 | 0.70 |

Lower thresholds for Tier 1 and Tier 2 prioritise avoiding expensive missed faults, whereas the higher threshold for Tier 3 reduces unnecessary shutdowns.

The thresholds were selected through manual experimentation and consideration of the financial cost matrix.

### 5. Financial Cost Evaluation

A custom scoring function calculates the total financial cost incurred by false negatives and false positives across the test set.

## Results

| Metric | Result |
|---|---:|
| Test Accuracy | 97.95% |
| Total Financial Cost | $9,102,000 |

The reported financial cost is calculated using the tier-specific thresholds on the held-out test set.

## Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Repository Structure

```text
The-Machine-Whisperer/
│
├── README.md
├── notebooks/
│   └── predictive_maintenance.ipynb
├── data/
│   └── README.md
├── requirements.txt
└── .gitignore
```

## Limitations

- Median imputation was performed before the train-test split in the original implementation, which can introduce data leakage.
- Thresholds were selected through manual experimentation rather than systematic validation-based optimisation.
- Further model comparisons and per-tier evaluation could improve the analysis.

## Context

An individual data science project completed as part of the IIT Kanpur Consulting Group Secretary Recruitment, under Section A – Data Science, Task 1: The Machine Whisperer.
