# 🩺 Diabetes Prediction Analysis

This repository contains a comprehensive Machine Learning project to predict diabetes onset using the **Pima Indians Diabetes Dataset**. The project covers the entire pipeline: from data preprocessing and feature scaling to a comparative study of various classification algorithms.

## 🎯 Project Objective
The primary goal is to develop a reliable classification model to assist in diabetes diagnosis. In medical analytics, we aim for a balance between **Accuracy** and **Recall** (to minimize missing actual diabetes cases, i.e., False Negatives).

## 📊 Dataset Overview
The dataset contains several medical health indicators:
* **Pregnancies**: Number of times pregnant.
* **Glucose**: Plasma glucose concentration.
* **Blood Pressure, Skin Thickness, Insulin, BMI**.
* **Diabetes Pedigree Function**: Genetic influence score.
* **Age**: Patient's age.
* **Outcome**: Target variable (0: Healthy, 1: Diabetic).

## 🧪 Model Evolution & Experiments

I evaluated multiple algorithms to find the most robust predictor for this clinical dataset.

### 1. k-Nearest Neighbors (k-NN) with Scaling
* **Approach**: Applied `StandardScaler` to normalize features and used `GridSearchCV` for optimization.
* **Findings**: The best $k=19$ achieved **73% accuracy**. While decent, it showed lower sensitivity in detecting positive cases.



### 2. Ensemble Methods (Random Forest & XGBoost)
* **Random Forest**: Provided a solid **75% accuracy** and the highest **Recall (0.69)**. It proved to be highly effective at identifying the majority of diabetic patients.
* **XGBoost**: Despite its complexity, it achieved **73% accuracy**, suggesting that on a small dataset, simpler tree-based models often perform better.



### 3. Logistic Regression (Final Champion)
* **Performance**: Reached the highest overall **Accuracy (77%)** and **Precision (0.69)**.
* **Why it won**: Logistic Regression provides a stable linear decision boundary that generalized better for this specific data distribution.



---

## 📈 Final Results Summary

| Model                          | Accuracy | Precision (1) | Recall (1) | F1-Score |
|--------------------------------|----------|---------------|------------|----------|
| k-Nearest Neighbors (Scaled)    | 73%      | 0.63          | 0.60       | 0.62     |
| **Random Forest** | 75%      | 0.63          | **0.69** | 0.66     |
| XGBoost                        | 73%      | 0.62          | 0.67       | 0.64     |
| **Logistic Regression** | **77%** | **0.69** | 0.65       | **0.67** |

### Confusion Matrix Insights
The final Logistic Regression model demonstrates a strong ability to classify healthy individuals correctly while maintaining a reliable detection rate for diabetic patients.



## 🛠️ Tech Stack
* **Language:** Python 3.x
* **Data Handling:** Pandas, NumPy
* **Machine Learning:** Scikit-Learn, XGBoost, LightGBM
* **Visualization:** Matplotlib, Seaborn
* **Model Export:** Joblib

## 💡 Key Insights
* **Glucose is the Key Factor:** Feature importance analysis consistently identified **Glucose** levels as the most significant predictor.
* **The Importance of Scaling:** Algorithms like k-NN and Logistic Regression saw significant performance gains after applying `StandardScaler`.
* **Simplicity vs Complexity:** In smaller datasets (768 rows), classic models like Logistic Regression often outperform complex boosting trees due to lower variance.

---

## 🚀 How to Use
1. **Clone the repo:**
   ```bash
   git clone [https://github.com/yourusername/diabetes-prediction.git](https://github.com/yourusername/diabetes-prediction.git)
