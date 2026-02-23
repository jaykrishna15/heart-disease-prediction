# ❤️ Heart Disease Prediction App

A Machine Learning web application built using **Scikit-Learn** and **Streamlit** to predict the risk of heart disease based on medical parameters.

---

## 🚀 Project Overview

This project uses supervised machine learning models to classify whether a patient is at risk of heart disease.

The best model was selected after:

- Data preprocessing
- Feature scaling
- Model comparison
- Hyperparameter tuning using GridSearchCV

The final model is deployed using Streamlit.

---

## 📊 Dataset Information

The dataset contains medical attributes such as:

- Age
- Sex
- Chest Pain Type
- Resting Blood Pressure
- Cholesterol
- Maximum Heart Rate
- ST Depression (oldpeak)
- Number of Major Vessels
- Thalassemia
- Target (0 = No Disease, 1 = Disease)

---

## 🛠️ Technologies Used

- Python 3.10
- Pandas
- NumPy
- Scikit-learn
- Streamlit
- Pickle

---

## ⚙️ Machine Learning Workflow

1. Data Cleaning
2. Feature Selection
3. Scaling (StandardScaler for numeric features)
4. Model Training:
   - KNN
   - Logistic Regression
   - Naive Bayes
   - Decision Tree
5. Hyperparameter Tuning using GridSearchCV
6. Model Evaluation using:
   - Accuracy
   - Precision
   - Recall
   - F1 Score
7. Deployment using Streamlit

---

## 📁 Project Structure
heart_disease/
│
├── heart_model.pkl
├── app.py
├── requirements.txt
└── README.md


---

## 🧠 Model Performance

The final selected model achieved high accuracy after hyperparameter tuning.

For medical datasets, **Recall** was considered an important metric to reduce False Negatives.

---

## 📌 Future Improvements

- Add ROC-AUC visualization
- Deploy to Streamlit Cloud
- Add login authentication
- Connect to a database
- Add MLflow experiment tracking

---

## 👨‍💻 Author

Jaya Krishna Golla  
Data Analyst | Machine Learning Enthusiast  