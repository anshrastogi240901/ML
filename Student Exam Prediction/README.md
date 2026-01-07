# Student Exam Performance Prediction (Machine Learning)

A machine learning project developed to predict student performance accuracy (%) based on study patterns and preparation-related features using supervised regression techniques.

---

## Project Overview
This project applies machine learning to analyze how different preparation factors influence student performance. Using historical student preparation data, the model predicts expected accuracy levels, helping understand which factors contribute most to academic outcomes.

The project demonstrates an end-to-end regression workflow including preprocessing, feature scaling, model training, and evaluation.

---

## Objectives
- Predict student accuracy (%) using preparation-related variables  
- Identify key factors influencing student performance  
- Build and evaluate a regression-based ML model  
- Demonstrate practical application of machine learning in education analytics  

---

## Problem Statement
Educational performance is influenced by multiple preparation variables, but their individual impact is often unclear. This project aims to predict student accuracy levels using structured data to better understand performance drivers and variability.

---

## Dataset Description
The dataset contains student preparation-related attributes such as:
- Study-related variables  
- Practice and preparation metrics  
- Performance-related indicators  

Target Variable:
- **Accuracy (%)**

Preprocessing steps include removal of non-informative columns (e.g., Date).

---

## Methodology

### 1. Data Preprocessing
- Loaded dataset using Pandas
- Removed irrelevant columns
- Split data into features (X) and target (y)
- Performed train–test split (80–20)

---

### 2. Feature Scaling
- Applied StandardScaler to normalize feature values
- Ensured consistent scaling across training and test datasets

---

### 3. Model Development
- Implemented **Random Forest Regressor**
- Trained model on scaled training data
- Generated predictions on unseen test data

---

### 4. Model Evaluation
Model performance evaluated using:
- **R² Score** – to measure explained variance  
- **Mean Absolute Error (MAE)** – to measure average prediction error  

These metrics help assess both accuracy and robustness of predictions.

---

## Results & Insights
- The Random Forest model captures non-linear relationships effectively  
- Prediction error remains within an acceptable range  
- Certain preparation-related features significantly influence accuracy outcomes  
- The model generalizes well on test data  

---

## Tools & Technologies Used
- Python  
- Pandas, NumPy  
- Scikit-learn  
- Random Forest Regressor  
- Jupyter Notebook  

---

## Use Cases
- Education analytics projects  
- Student performance modeling  
- Regression-based ML portfolio work  
- Academic and ML interview demonstrations  

---

## Limitations
- Model performance depends on feature quality and completeness  
- Predictions indicate trends, not guaranteed outcomes  
- External factors affecting performance are not captured  

---

## Disclaimer
This project is intended for **educational and analytical purposes only** and should not be used for real-world academic evaluation or decision-making.

---
