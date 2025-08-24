# 🌲 Forest Cover Type Classification

[![Python](https://img.shields.io/badge/python-3.8%2B-blue.svg)](https://www.python.org/)
[![Scikit-learn](https://img.shields.io/badge/scikit--learn-1.x-orange.svg)](https://scikit-learn.org/)
[![XGBoost](https://img.shields.io/badge/XGBoost-1.x-green.svg)](https://xgboost.readthedocs.io/)

## 📌 Overview
This project predicts **forest cover types** (7 categories) using cartographic and environmental features.  
We use the **[Forest Cover Type dataset](https://www.kaggle.com/datasets/uciml/forest-cover-type-dataset)** (UCI → Kaggle) and apply:

- Logistic Regression (baseline)  
- Random Forest  
- XGBoost  

The pipeline includes **data preprocessing, training, evaluation, confusion matrices, feature importance**, and optional **hyperparameter tuning**.

---

## 📂 Dataset
- **Source**: [Kaggle — Forest Cover Type Dataset](https://www.kaggle.com/datasets/uciml/forest-cover-type-dataset)  
- **Instances**: 581,012  
- **Features**: 54  
  - 10 quantitative features (elevation, slope, distances, hillshade, etc.)  
  - 4 wilderness area indicators (binary)  
  - 40 soil type indicators (binary)  
- **Target**: `Cover_Type` (1–7)  
  - 1 → Spruce/Fir  
  - 2 → Lodgepole Pine  
  - 3 → Ponderosa Pine  
  - 4 → Cottonwood/Willow  
  - 5 → Aspen  
  - 6 → Douglas-fir  
  - 7 → Krummholz  

---

## ⚙️ Project Structure

```graphql
forest-cover-type/
├── README.md
├── covtype.csv                  # dataset (download from Kaggle)
├── forest_classification.ipynb  # Jupyter Notebook (step-by-step workflow)
└── forest_classification.py     # Python script version
```

📌 Example Output
```java
=== Model Comparison (Test) ===
                 Model  Accuracy  MacroF1
RandomForest (default)   0.9547   0.9250
     LogReg (baseline)   0.7235   0.5307
     XGBoost (default)   0.9460   0.9185
```
