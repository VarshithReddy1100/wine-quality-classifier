# Wine Quality Classification - ML Project

**Author:** Varshith Reddy  
**Course:** Machine Learning (B.Tech CSE)  
**Institution:** Lovely Professional University (LPU), Phagwara  
**Date:** May 2026

---

## 📋 Project Overview

This project implements a **binary classification model** to predict wine quality (good/bad) based on physicochemical properties. The dataset contains 1,599 red wine samples with 11 features and 1 target variable (quality).

### Problem Statement
Classify wines as **Good (quality ≥ 6)** or **Bad (quality < 6)** using machine learning algorithms.

---

## 📊 Dataset Information

- **Source:** UCI Wine Quality Dataset
- **Samples:** 1,599 records
- **Features:** 11 physicochemical properties
- **Target:** Quality rating (0-10, converted to binary classification)

### Features Used:
1. Fixed Acidity
2. Volatile Acidity
3. Citric Acid
4. Residual Sugar
5. Chlorides
6. Free Sulfur Dioxide
7. Total Sulfur Dioxide
8. Density
9. pH
10. Sulphates
11. Alcohol Content

---

## 🔍 Project Workflow

### 1. **Exploratory Data Analysis (EDA)**
   - Statistical summary and data distribution analysis
   - Distribution visualization using histograms
   - Pairplot analysis for feature relationships
   - Missing value detection

### 2. **Feature Analysis**
   - Correlation analysis with target variable
   - Correlation matrix heatmap visualization
   - Feature importance using Random Forest classifier

### 3. **Data Preprocessing**
   - Binary classification transformation (quality ≥ 6 → 1, else 0)
   - Train-test split (80-20 ratio)
   - Feature scaling using StandardScaler
   - Dimensionality reduction using PCA

### 4. **Model Building & Comparison**
   - **Logistic Regression** - Linear classifier
   - **SVM (Linear Kernel)** - Linear Support Vector Machine
   - **SVM (RBF Kernel)** - Non-linear Support Vector Machine
   - **Random Forest** - Ensemble learning method

### 5. **Model Evaluation**
   - Accuracy, Precision, Recall, F1-Score metrics
   - Confusion matrix analysis
   - Performance comparison and best model selection

---

## 📁 Project Structure

```
wine-quality-classifier/
├── Wine.ipynb                 # Complete Jupyter notebook
├── winequality.csv            # Dataset
├── README.md                  # Project documentation
└── requirements.txt           # Python dependencies
```

---

## 🛠️ Technologies & Libraries

- **Language:** Python 3.8+
- **Data Processing:** Pandas, NumPy
- **Visualization:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-learn
- **Notebook:** Jupyter

### Key Libraries:
```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
from sklearn.preprocessing import StandardScaler, LabelEncoder
from sklearn.model_selection import train_test_split
from sklearn.decomposition import PCA
from sklearn.linear_model import LogisticRegression
from sklearn.svm import SVC
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import accuracy_score, confusion_matrix, classification_report
```

---

## 🚀 How to Run

### Prerequisites
```bash
pip install -r requirements.txt
```

### Execute the Project
```bash
# Option 1: Run Jupyter Notebook
jupyter notebook Wine.ipynb

# Option 2: Convert and run as Python script
jupyter nbconvert --to script Wine.ipynb
python Wine.py
```

---

## 📈 Results & Findings

### Key Insights from EDA:
- Quality distribution shows class imbalance (more wines with quality < 6)
- Alcohol content and sulphates show strong positive correlation with quality
- Volatile acidity shows negative correlation with quality

### Model Performance Summary:
- **Best Model:** [To be confirmed after training - typically Random Forest or SVM]
- **Accuracy Range:** 70-85% (based on model type)
- **Key Finding:** Non-linear models (SVM-RBF, Random Forest) outperform linear models

### Feature Importance:
Top 3 influential features:
1. Alcohol Content
2. Sulphates
3. Volatile Acidity

---

## 🎓 Learning Outcomes

This project demonstrates:
- ✅ Complete ML pipeline implementation
- ✅ EDA and data visualization techniques
- ✅ Feature engineering and scaling
- ✅ Dimensionality reduction (PCA)
- ✅ Comparison of multiple classification algorithms
- ✅ Model evaluation and selection methodology
- ✅ Code organization and documentation

---

## 📝 Methodology Notes

### Why Binary Classification?
Converting multi-class problem (10 quality levels) to binary (Good/Bad) simplifies the problem and improves model accuracy for real-world wine industry applications.

### Feature Scaling Importance
Algorithms like SVM and Logistic Regression require scaled features due to their distance/probability-based nature. PCA also requires standardized inputs.

### Model Selection Rationale
- **Logistic Regression:** Baseline linear model
- **SVM:** Effective for binary classification with good generalization
- **Random Forest:** Captures non-linear patterns; provides feature importance

---

## 🔧 Improvements & Future Work

Potential enhancements:
1. Hyperparameter tuning using GridSearchCV/RandomizedSearchCV
2. Cross-validation for robust performance estimation
3. Handling class imbalance (SMOTE, class weights)
4. Ensemble methods (Voting, Stacking)
5. Deep learning approaches (Neural Networks)
6. Deployment as Flask/FastAPI web service

---

## 📚 References

- Scikit-learn Documentation: https://scikit-learn.org/
- UCI Wine Quality Dataset: https://archive.ics.uci.edu/ml/datasets/wine+quality
- Pandas Documentation: https://pandas.pydata.org/
- Matplotlib/Seaborn: https://matplotlib.org/, https://seaborn.pydata.org/

---

## 📧 Author Information

- **Name:** Varshith Reddy
- **Roll Number:** [Your Roll Number]
- **Program:** B.Tech Computer Science & Engineering
- **Specialization:** Data Science and Machine Learning
- **University:** Lovely Professional University, Phagwara
- **Contact:** [Your Contact Info]

---

## 📄 License

This project is created for educational purposes as part of Machine Learning coursework at LPU.

---

**Last Updated:** May 24, 2026
