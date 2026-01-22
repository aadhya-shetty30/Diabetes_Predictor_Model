# Diabetes Predictor Model 🩺

This project is a **Machine Learning–based Diabetes Prediction System** that predicts whether a person is diabetic based on medical input features.  
The model is trained using Python and popular ML libraries and was developed in **Google Colab**.

---

## 📌 Project Overview

Diabetes is a chronic disease that requires early detection.  
This project uses a **supervised machine learning classifier** to predict diabetes outcomes from patient health data.

---

## 🧠 Machine Learning Model

- Algorithm used: **Support Vector Machine (SVM)**  
- Kernel: **Linear**
- Task: **Binary Classification**
- Target Variable: `Outcome`  
  - `0` → Non-diabetic  
  - `1` → Diabetic

---

## 📊 Dataset Features

The dataset includes medical attributes such as:

- Pregnancies  
- Glucose  
- BloodPressure  
- SkinThickness  
- Insulin  
- BMI  
- DiabetesPedigreeFunction  
- Age  

---

## 🛠️ Technologies Used

- Python  
- NumPy  
- Pandas  
- Scikit-learn  
- Matplotlib  
- Seaborn  
- Google Colab  

---

## 📁 Repository Structure


---

## 🚀 How to Use the Model

### 1️⃣ Load the model
```python
import pickle

with open("diabetes_model.pkl", "rb") as f:
    model = pickle.load(f)
import numpy as np

input_data = np.array([[5,116,74,0,0,25.6,0.201,30]])
prediction = model.predict(input_data)

if prediction[0] == 1:
    print("Diabetic")
else:
    print("Not Diabetic")


Data Visualization

The project includes:

Correlation heatmaps

Feature analysis

Outcome distribution plots

These help understand feature importance and data relationships.
