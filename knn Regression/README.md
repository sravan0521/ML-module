# KNN Regression – Medical Insurance Cost Prediction

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11-blue?logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-orange?logo=scikitlearn&logoColor=white" />
  <img src="https://img.shields.io/badge/Algorithm-KNN%20Regression-green" />
  <img src="https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white" />
  <img src="https://img.shields.io/badge/NumPy-Computing-013243?logo=numpy&logoColor=white" />
  <img src="https://img.shields.io/badge/Matplotlib-Visualization-blue" />
  <img src="https://img.shields.io/badge/Seaborn-EDA-4C72B0" />
  <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white" />
</p>

<p align="center">
  <b>Regression | StandardScaler | Minkowski | Manhattan | Chebyshev</b>
</p>

---

## 📌 Project Overview

This project implements a **K-Nearest Neighbors (KNN) Regression** algorithm to predict individual medical insurance charges based on personal and demographic information.

The project explores different distance metrics — Minkowski, Manhattan, and Chebyshev — to evaluate their impact on prediction performance and identify the best-performing model.

## 🎯 Project Objective

The main objective is to build a machine learning regression model that predicts medical insurance charges using features such as:

- Age
- Gender
- Body Mass Index (BMI)
- Number of Children
- Smoking Status
- Residential Region

Additionally, the project compares different distance metrics to determine which performs best on the selected dataset.

## 📂 Dataset Information

**Dataset Name:** Medical Cost Personal Dataset (Insurance Dataset)

**Source:** [Kaggle – Medical Cost Personal Dataset](https://www.kaggle.com/datasets/mirichoi0218/insurance)

**Initial Dataset Shape:** 1,338 Rows × 7 Columns

**Final Dataset Shape:** 1,337 Rows × 12 Columns

### Dataset Features

| Feature | Description |
|---|---|
| age | Age of the individual |
| sex | Gender |
| bmi | Body Mass Index |
| children | Number of children |
| smoker | Smoking status |
| region | Residential region |
| charges | Medical insurance charges |

**Target Variable:** `charges`

Since the target variable is continuous and numerical, this is a **Regression Problem**.

## 🔍 Exploratory Data Analysis (EDA)

The following exploratory data analysis steps were performed:

- Dataset structure and shape analysis.
- Data type identification.
- Statistical summary using `describe()`.
- Missing value analysis.
- Duplicate record detection.
- Distribution analysis of insurance charges.
- Identification of categorical and numerical features.

### Dataset Findings

- Initial records: 1,338
- Duplicate records detected: 1
- Missing values: 0
- Final records after duplicate removal: 1,337

## ⚙️ Data Preprocessing

The following preprocessing techniques were applied:

1. Removed duplicate records.
2. Checked and handled missing values (no missing values were found).
3. Converted categorical variables into numerical format using **One-Hot Encoding**.
4. Separated independent variables (X) and dependent variable (y).
5. Split the dataset into training and testing sets.
6. Applied **StandardScaler** for feature scaling.

### Train-Test Split

- Training Data: 80%
- Testing Data: 20%
- Random State: 42

## 🤖 Model Implementation

Implemented the KNN Regressor using Scikit-learn.

### Algorithm: K-Nearest Neighbors Regression

**Model Parameters:**

- Number of Neighbors (`n_neighbors`): 5
- Feature Scaling: StandardScaler
- Distance Metrics:
  - Minkowski
  - Manhattan
  - Chebyshev

All three models were trained using the same training dataset and evaluated using the same testing dataset.

## 📊 Model Evaluation

The models were evaluated using the following regression metrics:

- **MAE:** Mean Absolute Error
- **MSE:** Mean Squared Error
- **RMSE:** Root Mean Squared Error
- **R² Score:** Coefficient of Determination

### Distance Metric Comparison

| Distance Metric | MAE | MSE | RMSE | R² Score |
|---|---:|---:|---:|---:|
| Minkowski | 3494.66 | 30343819.73 | 5508.52 | 0.8349 |
| Manhattan | 3532.44 | 31644430.00 | 5625.34 | 0.8278 |
| **Chebyshev** | **3419.38** | **29707931.23** | **5450.50** | **0.8383** |

### 🏆 Best Performing Model: Chebyshev

Based on the evaluation results, the **Chebyshev distance metric** achieved the best performance among the three tested distance metrics.

| Evaluation Metric | Best Result |
|---|---:|
| MAE | 3419.38 |
| MSE | 29707931.23 |
| RMSE | 5450.50 |
| R² Score | 0.8383 |

**Model Performance:** R² Score of approximately **83.83%**.

Chebyshev achieved the lowest MAE, MSE, and RMSE, along with the highest R² score.

## 📈 Data Visualization

The following visualizations were generated during the project:

- Distribution of Medical Insurance Charges.
- Actual vs. Predicted Values.
- Distance Metric Performance Comparison.

These visualizations help understand the dataset distribution and evaluate model performance.

## 🔮 Prediction on New Unseen Data

A new customer record was created to test the trained Chebyshev KNN Regression model.

### Input Details

| Feature | Value |
|---|---|
| Age | 30 |
| BMI | 25.5 |
| Children | 1 |
| Gender | Female |
| Smoker | No |
| Region | Northeast |

### Prediction Result

```text
Predicted Insurance Charges: 8851.06653
```

The trained model successfully generated a prediction for the new unseen customer data.

## 💡 Key Learnings

- Understood the working principle of KNN Regression.
- Learned the importance of feature scaling in distance-based algorithms.
- Practiced data preprocessing and One-Hot Encoding.
- Explored different distance metrics in KNN.
- Evaluated regression models using MAE, MSE, RMSE, and R² Score.
- Compared model performance to identify the best distance metric.
- Learned to generate predictions using new unseen data.

## 📁 Project Structure

```text
KNN-Regression/
│
├── insurance.csv
├── KNN_Regression.ipynb
└── README.md
```

## ✅ Conclusion

This project successfully demonstrates the implementation of **K-Nearest Neighbors Regression** for medical insurance cost prediction.

Three distance metrics — Minkowski, Manhattan, and Chebyshev — were implemented and compared.

Among them, **Chebyshev achieved the best performance**, with an R² score of **0.8383 (83.83%)**.

Through this project, practical experience was gained in data preprocessing, exploratory data analysis, feature scaling, regression modelling, model evaluation, and prediction using Scikit-learn.

---

<p align="center">
  <b>Machine Learning | KNN Regression | Medical Insurance Cost Prediction</b>
</p>
