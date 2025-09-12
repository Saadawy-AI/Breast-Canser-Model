# Breast Cancer Detection using Machine Learning  

## 📌 Overview  
This project builds a machine learning model to detect breast cancer (malignant vs benign) using the Breast Cancer Wisconsin dataset.  
The goal is to classify whether a tumor is malignant (cancerous) or benign (non-cancerous) based on diagnostic features.  

---

## 📂 Dataset  
- Source: sklearn.datasets.load_breast_cancer  
- Samples: 569  
- Features: 30 numerical features (e.g., mean radius, texture, smoothness, concavity, etc.)  
- Target:  
  - 0 → Malignant  
  - 1 → Benign  

---

## ⚙️ Project Workflow  

1. Data Loading & Exploration  
   - Loaded dataset from scikit-learn.  
   - Explored feature distributions and correlations.  

2. Preprocessing  
   - Normalized/standardized features.  
   - Split data into train/test sets.  

3. Modeling  
   Implemented ML algorithm:
   - Support Vector Machine (SVM)

4. Evaluation Metrics  
   - Accuracy  
   - Precision, Recall, F1-score  
   - Confusion Matrix  

---

## 📊 Results  
- Models achieved high accuracy (>95%).  
- Logistic Regression and Random Forest gave the best trade-off between accuracy and interpretability.  

---

## 🚀 How to Run  

1. Clone this repo:  
   `bash
   git clone https://github.com/Saadawy-AI/breast-cancer-Model.git
   cd breast-cancer-Model
