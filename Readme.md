# Heart Disease Prediction using Machine Learning

## Overview

This project predicts the likelihood of heart disease using machine learning algorithms based on patient medical data.

It demonstrates a complete machine learning pipeline including data preprocessing, feature engineering, model training, evaluation, and optimization.

---

## Dataset

The dataset contains patient medical attributes such as:

- Age
- Sex
- Chest pain type
- Blood pressure
- Cholesterol
- Maximum heart rate
- Exercise-induced angina

Target:
- 1 = Heart Disease
- 0 = No Heart Disease

---

## Workflow

### 1. Data Exploration
- Checked dataset structure
- Visualized distributions
- Analyzed correlations

### 2. Data Preprocessing
- Cleaned column names
- Handled categorical variables
- Scaled numerical features

### 3. Feature Engineering
Created new features:
- Cholesterol / Age
- Heart Rate / Age
- Blood Pressure / Age

### 4. Model Training
Models used:
- Logistic Regression
- KNN
- Random Forest
- SVM

### 5. Model Evaluation
Metrics used:
- Accuracy
- Precision
- Recall
- F1 Score
- Cross-validation

### 6. Model Analysis
- Confusion Matrix
- ROC Curve
- AUC Score

### 7. Hyperparameter Tuning
- Used GridSearchCV
- Optimized Random Forest model

---

## Results

The Random Forest model performed best after tuning, achieving strong performance across all evaluation metrics.

---

## Visualizations

### Correlation Heatmap
![Heatmap](images/correlation_heatmap.png)

### Confusion Matrix
![Confusion Matrix](images/confusion_matrix.png)

### ROC Curve
![ROC Curve](images/roc_curve.png)

### Feature Importance
![Feature Importance](images/feature_importance.png)

---

## Project Structure
Heart-Disease-Prediction-ML/
├── data/
├── notebooks/
├── images/
├── README.md
├── requirements.txt

---

## Installation

```bash
git clone https://github.com/Habibshahx/Heart-Disease-Prediction-ML.git
cd Heart-Disease-Prediction-ML
pip install -r requirements.txt
jupyter notebook 
```
---

## Technologies Used
Python
Pandas
NumPy
Scikit-learn
Matplotlib
Seaborn

---
## Author
Habib Shah