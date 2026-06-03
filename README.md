# 🏠 House Price Prediction (Ames Housing)

This project predicts house prices using the Ames Housing dataset and a Linear Regression model.

---

## 📌 Project Overview

The goal of this project is to build a machine learning model that predicts house prices based on various property features such as:

- Living area
- Overall quality
- Basement size
- Garage features
- Year built
- Neighborhood and other categorical variables

---

## 📊 Dataset

The dataset used is the **Ames Housing dataset**, which contains detailed information about residential homes.

---

## 🔧 Workflow

The project follows these main steps:

1. Data Collection
2. Data Cleaning
   - Handling missing values
   - Removing duplicates
   - Treating outliers
3. Feature Exploration (EDA)
4. Data Preprocessing
   - One-hot encoding
   - Feature scaling
5. Model Training
   - Linear Regression
6. Model Evaluation
   - RMSE
   - R² Score

---

## 🤖 Model

- Algorithm: Linear Regression
- Scaler: StandardScaler

---

## 📈 Results

- RMSE: *your value here*
- R² Score: *your value here*

---

## 📦 Files in this repository

- `notebook.ipynb` — full analysis and model training
- `house_price_model.pkl` — trained model
- `scaler.pkl` — preprocessing scaler
- `model_features.pkl` — feature columns

---

## 🚀 How to use the model

```python
import joblib
import pandas as pd

model = joblib.load('house_price_model.pkl')
scaler = joblib.load('scaler.pkl')
features = joblib.load('model_features.pkl')

# example input (must match training features)
X = pd.DataFrame([sample_data], columns=features)

X_scaled = scaler.transform(X)
prediction = model.predict(X_scaled)

print(prediction)
