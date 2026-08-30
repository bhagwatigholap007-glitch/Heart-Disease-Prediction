# ❤️ Heart Disease Prediction Using Machine Learning

## 📌 Project Overview

Heart Disease Prediction is a Machine Learning project that predicts whether a person is likely to have heart disease based on medical attributes.

The project uses a Heart Disease dataset containing **303 patient records** and **13 medical features**. A **Logistic Regression** model is trained to classify whether a patient has heart disease.

The project is implemented using **Python, Pandas, NumPy, and Scikit-learn**.

---

## 🎯 Project Objective

The main objective of this project is to develop a Machine Learning model that can analyse patient medical information and predict the presence of heart disease.

The project includes:

- Data collection and loading
- Data analysis
- Checking missing values
- Statistical analysis
- Target variable analysis
- Feature and target separation
- Train-test splitting
- Logistic Regression model training
- Model evaluation
- Heart disease prediction

---

## 📊 Dataset Information

The dataset used in this project is:

`heart_disease_data.csv`

### Dataset Details

- Total Records: **303**
- Total Columns: **14**
- Input Features: **13**
- Target Variable: **1**
- Missing Values: **None**

### Features Used

| Feature | Description |
|---|---|
| age | Age of the patient |
| sex | Gender information |
| cp | Chest pain type |
| trestbps | Resting blood pressure |
| chol | Cholesterol level |
| fbs | Fasting blood sugar |
| restecg | Resting ECG result |
| thalach | Maximum heart rate achieved |
| exang | Exercise-induced angina |
| oldpeak | ST depression value |
| slope | Slope of the ST segment |
| ca | Number of major vessels |
| thal | Thalassemia-related value |
| target | Heart disease prediction result |

### Target Values

- **0 → No Heart Disease**
- **1 → Heart Disease Present**

Dataset distribution:

- Heart Disease Present: **165**
- No Heart Disease: **138**

---

## 🛠️ Technologies Used

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Scikit-learn

---

## 🤖 Machine Learning Algorithm

The Machine Learning algorithm used in this project is:

### Logistic Regression

Logistic Regression is a supervised Machine Learning algorithm used for classification problems.

The model predicts one of two classes:

- **0 → No Heart Disease**
- **1 → Heart Disease Present**

---

## 🔄 Project Workflow

```text
Heart Disease Dataset
        ↓
Data Loading
        ↓
Data Analysis
        ↓
Missing Value Check
        ↓
Statistical Analysis
        ↓
Feature and Target Separation
        ↓
Train-Test Split
        ↓
Logistic Regression
        ↓
Model Training
        ↓
Model Evaluation
        ↓
Heart Disease Prediction
