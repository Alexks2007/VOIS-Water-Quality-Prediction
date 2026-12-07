# VOIS-Water-Quality-Prediction
Final project 
# Water Quality Prediction and Analysis (VOIS AICTE Batch 2)

## Overview
This project analyzes a water quality dataset (3,276 samples, 9 physicochemical features) to predict water potability (`0` = Non-Potable, `1` = Potable) using leak-free `scikit-learn` pipelines.

## Key Steps
- **Data Exploration & Cleaning:** Checked for duplicates (0 found) and missing values (`ph`: 491, `Sulfate`: 781, `Trihalomethanes`: 162). Identified class imbalance (~61% Non-Potable, ~39% Potable).
- **Visualization:** Plotted class distribution, feature histograms/boxplots by potability, and a correlation heatmap.
- **Modeling:** Trained Logistic Regression, Decision Tree, and Random Forest inside `scikit-learn` Pipelines using median imputation, scaling (for Logistic Regression), and `class_weight="balanced"`.
- **Evaluation:** Compared models on Accuracy, Precision, Recall, F1-Score, and Confusion Matrices, inspected feature importance, tested a sample reading, and exported trained models using `joblib`.

## Results & Limitations
- **Best Model:** Random Forest achieved the highest F1-score (~0.51) and ~65% accuracy (slightly above the 61% majority-class baseline).
- **Limitations:** Feature correlations with potability are very weak (≤ 0.03), and the dataset lacks critical biological and toxicological indicators (e.g., bacteria, heavy metals). These predictions are for educational screening only and cannot replace certified laboratory testing.
