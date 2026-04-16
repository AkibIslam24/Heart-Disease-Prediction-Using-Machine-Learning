# Cardiovascular Risk Prediction System

A high-performance machine learning system designed to predict the probability of cardiovascular disease using clinical patient data. This project compares **XGBoost** and **Artificial Neural Networks (ANN)**, ultimately utilizing an optimized XGBoost model for its superior predictive power on tabular medical data.

## 🚀 Project Overview
This repository provides a complete pipeline for cardiovascular risk assessment. It transforms 11 raw clinical inputs into a 15-feature vector to provide high-accuracy binary classification (Cardio vs. Non-Cardio).

### Key Performance Metrics
- **Best Model:** XGBoost Classifier
- **ROC-AUC Score:** 0.8108
- **Accuracy:** ~74%

## 🛠️ Features
- **Comparative Analysis:** Detailed performance comparison between Gradient Boosting (XGBoost) and Deep Learning (ANN).
- **Interactive Dashboard:** A real-time clinical interface built with `IPyWidgets` for instant risk assessment.
- **Automated Feature Engineering:** Calculates BMI and handles One-Hot Encoding for categorical variables (Cholesterol/Glucose) internally.
- **Data Normalization:** Robust preprocessing pipeline using `StandardScaler` to ensure model stability.

## 📊 Technical Stack
* **Language:** Python 3.x
* **Modeling:** XGBoost, Scikit-learn, TensorFlow/Keras
* **Data Handling:** Pandas, NumPy
* **Interface:** IPyWidgets, HTML5

## 📋 Clinical Features Analyzed
The model processes the following 15 features for prediction:
1.  **Age** (Transformed from Years to Days)
2.  **Gender**
3.  **Height** (cm)
4.  **Weight** (kg)
5.  **Systolic Blood Pressure** (ap_hi)
6.  **Diastolic Blood Pressure** (ap_lo)
7.  **Cholesterol** (3 Levels: Normal, Above Normal, Critical)
8.  **Glucose** (3 Levels: Normal, Above Normal, Critical)
9.  **Smoking Status**
10. **Alcohol Intake**
11. **Physical Activity**
12. **BMI** (Calculated)
13. **One-Hot Encoded Categories** (chol_1, chol_2, chol_3, gluc_1, gluc_2, gluc_3)

## 💻 Implementation
To use the prediction dashboard:
1. Clone the repository or open the notebook in **Google Colab**.
2. Run the training cells to initialize the `StandardScaler` and `XGBClassifier`.
3. Use the interactive sliders and dropdowns to input patient data.
4. Click **"Analyze Patient"** to receive a probability score and risk classification.

## 📄 Thesis Context
This project was developed as part of a CSE Undergraduate Thesis focusing on the efficacy of ensemble learning methods versus deep learning architectures in the domain of preventative healthcare analytics.
