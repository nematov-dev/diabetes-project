# 🩺 Diabetes Prediction Analysis

This repository contains a comprehensive Machine Learning project to predict diabetes onset using the **Pima Indians Diabetes Dataset**. The project explores the full data science pipeline: from data preprocessing and feature scaling to evaluating multiple classification algorithms.

## 🎯 Project Objective
The goal is to develop a predictive model that can identify diabetes with high reliability. In a medical context, balancing **Accuracy** and **Recall** (minimizing False Negatives) is crucial to ensure potential cases aren't missed.

## 📊 Dataset Overview
The dataset includes several medical predictor variables and one target variable (`Outcome`):
* **Pregnancies**: Number of times pregnant
* **Glucose**: Plasma glucose concentration
* **Blood Pressure, Skin Thickness, Insulin, BMI**
* **Diabetes Pedigree Function**: Genetic influence
* **Age**

## 🧪 Model Evolution & Experiments

I experimented with several models to find the optimal balance between precision and sensitivity.

### 1. k-Nearest Neighbors (k-NN)
* Started as a baseline.
* **Findings**: Performance was highly sensitive to the value of $k$. After using `GridSearchCV`, $k=19$ was found to be optimal for this specific data structure, but the model struggled with high False Negative rates.

### 2. Random Forest & XGBoost
* **Random Forest**: Achieved a solid **75% Accuracy** and the highest **Recall (0.69)**. It proved robust against noise and handled feature importance well.
* **XGBoost/LightGBM**: While powerful, these models showed signs of overfitting due to the relatively small size of the dataset.

### 3. Logistic Regression (Final Choice)
* **Performance**: Achieved the best overall **Accuracy (77%)** and **Precision (0.69)**.
* **Why it won**: For this clinical dataset, a linear decision boundary provided the most stable generalization.



## 📈 Final Results Summary

| Model               | Accuracy | Precision (1) | Recall (1) | F1-Score |
|---------------------|----------|---------------|------------|----------|
| k-Nearest Neighbors | 75%      | 0.65          | 0.60       | 0.62     |
| **Random Forest** | 75%      | 0.63          | **0.69** | 0.66     |
| **Logistic Regression** | **77%** | **0.69** | 0.65       | **0.67** |

### Confusion Matrix (Logistic Regression)
The final model shows a strong ability to correctly classify healthy individuals while maintaining a respectable detection rate for diabetic patients.



## 🛠️ Tech Stack
* **Language:** Python
* **Libraries:** Pandas, NumPy, Scikit-Learn, XGBoost, LightGBM, Matplotlib, Seaborn
* **Model Deployment:** Joblib (for model persistence)

## 💡 Key Insights
* **Glucose is King:** Feature importance analysis consistently showed that Glucose levels are the primary predictor of diabetes.
* **Data Cleaning:** Handling "zero" values in physiological data (like BMI or Insulin) by replacing them with median values was critical for model performance.
* **Simplicity vs Complexity:** In smaller datasets, simpler models like Logistic Regression often outperform complex boosting trees.

---
## 🚀 How to use
The trained model is saved as `diabetes_model.pkl`. You can load it using `joblib` to make real-time predictions.
