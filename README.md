# 🩺 Breast Cancer Prediction Using Logistic Regression

A Machine Learning project that classifies breast tumors as **Benign** or **Malignant** using Logistic Regression on the Breast Cancer Wisconsin Diagnostic Dataset.

## 🎯 Objectives

- Perform Exploratory Data Analysis (EDA)
- Clean and preprocess the dataset
- Understand feature distributions and relationships
- Build a Logistic Regression classification model
- Evaluate the model using classification metrics

## 📊 Dataset

| Property | Details |
|---|---|
| Name | Breast Cancer Wisconsin Diagnostic Dataset |
| Records | 569 |
| Features | 30 numerical |
| Target | Diagnosis |
| Encoding | Benign (B) = 0, Malignant (M) = 1 |

## 🛠️ Tech Stack

Python · Pandas · NumPy · Matplotlib · Seaborn · Scikit-learn · Jupyter Notebook

## 🔄 Workflow

1. Data Loading
2. Data Cleaning
3. Exploratory Data Analysis
4. Data Visualization
5. Diagnosis Encoding
6. Feature and Target Separation
7. Train-Test Split
8. Feature Scaling (`StandardScaler`)
9. Model Training (Logistic Regression)
10. Prediction
11. Evaluation

## 🤖 Algorithm

**Logistic Regression** is a supervised learning algorithm for binary classification. It estimates the probability that a tumor is malignant and assigns a class based on that probability.

## 📈 Results

**Accuracy: 97.37%** (111 of 114 test samples correct)

### Confusion Matrix

| | Predicted Benign (0) | Predicted Malignant (1) |
|---|---|---|
| **Actual Benign (0)** | 70 | 1 |
| **Actual Malignant (1)** | 2 | 41 |

### Classification Metrics

| Class | Precision | Recall | F1-Score |
|---|---|---|---|
| Benign | 97.22% | 98.59% | 97.90% |
| Malignant | 97.62% | 95.35% | 96.47% |

## 💡 Key Learnings

- Data cleaning and preprocessing
- Exploratory Data Analysis and visualization
- Feature scaling
- Logistic Regression
- Classification model evaluation

## ⚠️ Disclaimer

This project is for educational purposes only. It is not intended for medical diagnosis or clinical decision-making.

## 👩‍💻 Author

**Keerthana S**
[GitHub](https://github.com/Keerthana073) · [LinkedIn](https://linkedin.com/in/keerthanasekar0703)
