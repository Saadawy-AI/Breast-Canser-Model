<div align="center">

# 🩺 Breast Cancer Classification

### Machine Learning · Support Vector Machines · Medical Data Exploration

<p>
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Scikit--learn-ML-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="Scikit-learn">
  <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter">
  <img src="https://img.shields.io/badge/Task-Binary%20Classification-2E8B57?style=for-the-badge" alt="Binary classification">
</p>

**An educational machine-learning notebook for classifying breast tumours as benign or malignant using diagnostic measurements.**

</div>

---

## 🎯 Project overview

This project explores a binary classification workflow using the **Breast Cancer Wisconsin Diagnostic dataset** available through scikit-learn. It uses numerical measurements computed from digitized images of fine needle aspirates to predict a diagnostic class.

> **Important:** This repository is for educational and experimentation purposes only. It is not a medical device and must not be used to diagnose, screen, or guide treatment.

## 📊 Dataset

| Property | Description |
|---|---|
| Dataset | Breast Cancer Wisconsin Diagnostic |
| Source | `sklearn.datasets.load_breast_cancer` |
| Observations | 569 |
| Predictors | 30 numerical features |
| Target | Benign / Malignant |
| Learning task | Supervised binary classification |

The dataset includes measurements such as radius, texture, perimeter, area, smoothness, compactness, concavity, and symmetry.

## 🧠 Models and workflow

The notebook focuses on **Support Vector Machine (SVM)** classification and compares kernel choices:

- Linear kernel
- Radial Basis Function (RBF) kernel
- Polynomial (Poly) kernel

### Experiment workflow

```mermaid
flowchart TD
    A[Load Wisconsin dataset] --> B[Explore features and labels]
    B --> C[Train / test split]
    C --> D[Feature scaling]
    D --> E[Train SVM variants]
    E --> F[Evaluate predictions]
    F --> G[Compare kernels and results]
```

### Evaluation

The notebook explores standard classification metrics:

| Metric | What it tells us |
|---|---|
| Accuracy | Overall proportion of correct predictions |
| Precision | Reliability of positive predictions |
| Recall | Share of actual positive cases identified |
| F1-score | Balance between precision and recall |
| Confusion matrix | Correct and incorrect predictions by class |

Refer to the notebook output for the experiment-specific scores. No single score is presented here as a clinical performance guarantee.

## 🗂️ Repository contents

```text
Breast-Canser-Model/
├── Breast-Canser Model.ipynb
├── Requirements.txt
└── README.md
```

## 🚀 Run locally

### 1. Clone the repository

```bash
git clone https://github.com/Saadawy-AI/Breast-Canser-Model.git
cd Breast-Canser-Model
```

### 2. Install dependencies

```bash
pip install -r Requirements.txt
```

### 3. Open the notebook

```bash
jupyter notebook "Breast-Canser Model.ipynb"
```

Run the notebook cells in order to reproduce the data exploration, preprocessing, SVM experiments, and evaluation.

## 🛠️ Technology stack

| Area | Tools |
|---|---|
| Language | Python |
| Data handling | NumPy, Pandas |
| Machine learning | scikit-learn |
| Visualization | Matplotlib / Seaborn (where used in the notebook) |
| Experiment environment | Jupyter Notebook |

## 🔭 Possible extensions

- Add stratified cross-validation for more stable comparisons.
- Tune `C`, `gamma`, and polynomial degree with a reproducible search.
- Compare SVM with Logistic Regression and tree-based baselines.
- Add per-class metrics and normalized confusion matrices.
- Package the preprocessing and estimator steps in a single scikit-learn Pipeline.

## 👤 Author

**Muhammad Mostafa Saadawy**  
[GitHub](https://github.com/Saadawy-AI) · [LinkedIn](https://www.linkedin.com/in/muhammad-saadawy) · [Portfolio](https://saadawy-portfolio.vercel.app)

---

<p align="center"><sub>Built as a machine-learning learning project · Results should be interpreted in the context of the dataset and its limitations.</sub></p>

<!-- Profile repository ordering refresh: position 10 of 14 -->
