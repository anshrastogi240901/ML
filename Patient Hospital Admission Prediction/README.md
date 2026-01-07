# Patient Hospital Admission Prediction (Machine Learning)

A machine learning project developed to predict whether a patient will be admitted to the hospital based on demographic details, symptoms, and clinical attributes using supervised classification techniques.

---

## Project Overview
This project analyzes patient-level healthcare data to predict hospital admission outcomes. By examining demographic information and reported symptoms, the model identifies patterns associated with higher admission likelihood.

The project demonstrates a complete ML workflow including exploratory data analysis, feature engineering, encoding, and model training for healthcare analytics.

---

## Objectives
- Predict patient hospital admission (Yes / No)  
- Analyze the impact of major and minor symptoms on admission outcomes  
- Perform feature engineering and encoding for categorical variables  
- Build a classification-based machine learning model  
- Demonstrate applied healthcare analytics using ML  

---

## Problem Statement
Hospitals need to anticipate patient admissions to manage resources such as beds, staff, and emergency readiness. This project aims to predict admission outcomes using historical patient data to support analytical understanding of admission drivers.

---

## Dataset Description
The dataset includes patient-related information such as:
- Demographic attributes (e.g., Gender)
- Major symptoms
- Minor symptoms
- Other clinical indicators

Target Variable:
- **Hospital Admission** (binary outcome)

---

## Methodology

### 1. Exploratory Data Analysis (EDA)
- Dataset structure and summary statistics
- Missing value analysis using heatmaps
- Distribution analysis of patient attributes
- Unique value analysis for symptom categories

---

### 2. Feature Engineering
- One-hot encoding applied to:
  - Major symptoms  
  - Minor symptoms  
- Gender encoded using dummy variables
- Engineered features combined with original dataset

---

### 3. Data Preparation
- Concatenated encoded variables with main dataset
- Prepared final feature matrix for model training

---

### 4. Model Development
- Supervised classification model trained on processed dataset
- Model learns relationships between symptoms, demographics, and admission outcome

---

### 5. Model Evaluation
- Model performance evaluated using classification metrics
- Predictions compared against actual admission outcomes

---

## Results & Insights
- Certain major symptoms significantly increase admission likelihood  
- Combination of symptoms provides stronger predictive power  
- Proper encoding of categorical medical data improves model performance  
- The model demonstrates effective learning of admission patterns  

---

## Tools & Technologies Used
- Python  
- Pandas, NumPy  
- Matplotlib, Seaborn  
- Scikit-learn  
- Jupyter Notebook  

---

## Use Cases
- Healthcare analytics projects  
- Admission risk analysis  
- Machine learning portfolio demonstration  
- Academic and interview case studies  

---

## Limitations
- Model performance depends on symptom reporting accuracy  
- Does not account for real-time clinical severity  
- Requires clinical validation before real-world application  

---

## Disclaimer
This project is intended for **educational and analytical purposes only** and does not provide medical advice or clinical decision support.

---
