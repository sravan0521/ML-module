# Breast Cancer Classification Using Logistic Regression

[![Python](https://img.shields.io/badge/Python-3.13-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Scikit-learn](https://img.shields.io/badge/Scikit--learn-Logistic%20Regression-orange?logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)
[![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![Gradio](https://img.shields.io/badge/Gradio-Deployment-orange?logo=gradio&logoColor=white)](https://www.gradio.app/)
[![Jupyter Notebook](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)](https://jupyter.org/)

## Project Overview

This project focuses on building a Machine Learning classification model to predict whether a breast tumor is **Benign or Malignant** using the Breast Cancer Wisconsin Diagnostic dataset.

Logistic Regression was implemented as the baseline model, followed by hyperparameter tuning using GridSearchCV to improve model performance.

The final tuned model achieved **98.25% accuracy** on the test dataset.

## Objectives

- Understand and analyze breast cancer diagnostic data.
- Perform data cleaning and exploratory data analysis.
- Apply feature selection and preprocessing techniques.
- Build a Logistic Regression classification model.
- Improve model performance using GridSearchCV.
- Evaluate models using classification metrics.
- Save and load the trained model and scaler.
- Deploy the model using Gradio.

## Dataset Information

**Dataset:** Breast Cancer Wisconsin Diagnostic Dataset

- Total records: 569
- Original columns: 33
- Input features: 30 numerical features
- Target column: `diagnosis`
- Target classes:
  - B – Benign (0)
  - M – Malignant (1)

The dataset contains tumor measurements such as radius, texture, perimeter, area, smoothness, compactness, concavity, and symmetry.

## Technologies & Libraries

| Technology | Purpose |
|---|---|
| Python | Programming language |
| NumPy | Numerical operations |
| Pandas | Data manipulation |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine Learning |
| StandardScaler | Feature scaling |
| Logistic Regression | Classification algorithm |
| GridSearchCV | Hyperparameter tuning |
| Joblib | Model serialization |
| Gradio | Model deployment |
| Jupyter Notebook | Development environment |

## Project Workflow

1. Problem Statement and Objective
2. Data Collection and Loading
3. Data Cleaning and Preprocessing
4. Exploratory Data Analysis (EDA)
5. Target Encoding
6. Feature Selection (X and y)
7. Train-Test Split
8. Feature Scaling using StandardScaler
9. Logistic Regression Model Building
10. Model Evaluation
11. Hyperparameter Tuning using GridSearchCV
12. Best Model Selection
13. Model Saving and Loading using Joblib
14. Testing with New Data
15. Gradio Deployment

## Model Building

### 1. Logistic Regression – Baseline Model

A Logistic Regression model was trained using the scaled training dataset.

### 2. Hyperparameter Tuning – GridSearchCV

GridSearchCV was used with 5-fold cross-validation to identify the best hyperparameters.

**Best Parameters:**

```python
{
    'C': 0.1,
    'max_iter': 1000,
    'penalty': 'l2',
    'solver': 'liblinear'
}
```

**Best Cross-Validation F1 Score:** 96.32%

## Model Performance

The baseline and tuned Logistic Regression models were evaluated using Accuracy, Precision, Recall, and F1 Score.

| Model | Accuracy | Precision | Recall | F1 Score |
|---|---:|---:|---:|---:|
| Logistic Regression | 96.49% | 97.50% | 92.86% | 95.12% |
| **Tuned Logistic Regression** | **98.25%** | **100%** | **95.24%** | **97.56%** |

### Final Model – Confusion Matrix

```text
[[72  0]
 [ 2 40]]
```

### Key Highlights

- Achieved **98.25% test accuracy**.
- Achieved **100% precision** for the malignant class.
- Achieved **95.24% recall** for the malignant class.
- Improved performance through automated hyperparameter tuning.
- Correctly classified 112 out of 114 test samples.

## Model Deployment

The final tuned Logistic Regression model was deployed using **Gradio**.

The application accepts 30 tumor measurement features as input and displays the predicted classification:

- Benign
- Malignant

The deployment was implemented directly inside the Jupyter Notebook without requiring a separate `app.py` file.

## Saved Model Files

- `logistic_regression_model.pkl` – Trained tuned Logistic Regression model.
- `standard_scaler.pkl` – Fitted StandardScaler used for preprocessing.

## Project Structure

```text
Breast-Cancer-Classification/
│
├── Breast_Cancer_Classification.ipynb
├── data.csv
├── logistic_regression_model.pkl
├── standard_scaler.pkl
└── README.md
```

## Key Learnings

- Practical implementation of Logistic Regression.
- Data preprocessing and exploratory data analysis.
- Importance of feature scaling.
- Model evaluation using classification metrics.
- Hyperparameter optimization using GridSearchCV.
- Saving and loading Machine Learning models.
- Deploying Machine Learning applications using Gradio.

## Conclusion

This project demonstrates an end-to-end Machine Learning classification workflow using Logistic Regression. Hyperparameter tuning improved the model's test accuracy from 96.49% to 98.25%.

The final model was saved, loaded, tested, and deployed using Gradio.

**Note:** This project is intended for educational purposes only. It is not a clinically validated medical diagnostic system.

---

**Developed as part of Machine Learning practice and learning.**
