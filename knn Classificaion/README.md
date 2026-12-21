# 💵 Banknote Authentication Using K-Nearest Neighbors (KNN)

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11-blue?logo=python" />
  <img src="https://img.shields.io/badge/Algorithm-KNN-orange" />
  <img src="https://img.shields.io/badge/Scikit--Learn-ML-F7931E?logo=scikitlearn" />
  <img src="https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas" />
  <img src="https://img.shields.io/badge/NumPy-Numerical%20Computing-013243?logo=numpy" />
  <img src="https://img.shields.io/badge/Matplotlib-Visualization-11557C" />
  <img src="https://img.shields.io/badge/Seaborn-Visualization-4C72B0" />
  <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter" />
  <img src="https://img.shields.io/badge/Accuracy-100%25-success" />
</p>

## 📌 Project Overview

This project implements a **Banknote Authentication Classification System** using the **K-Nearest Neighbors (KNN)** machine learning algorithm.

The primary objective is to classify banknotes into two categories:

- **Genuine Banknote (Class 0)**
- **Forged Banknote (Class 1)**

The model uses four numerical features extracted from banknote images to identify whether a banknote is genuine or forged.

The project demonstrates a complete supervised machine learning workflow, including data exploration, preprocessing, feature scaling, model training, evaluation, distance metric comparison, and prediction on unseen data.

---

## 🎯 Project Objectives

- Build a binary classification model using KNN.
- Understand the working principle of the K-Nearest Neighbors algorithm.
- Perform exploratory data analysis (EDA).
- Apply feature scaling using StandardScaler.
- Experiment with different distance metrics.
- Evaluate model performance using accuracy.
- Predict the class of a new banknote.

---

## 📂 Dataset Information

**Dataset Name:** Banknote Authentication Dataset

**Total Records:** 1,372

**Total Features:** 4 Independent Features + 1 Target Variable

| Feature | Description |
|---|---|
| Variance | Variance of Wavelet Transformed Image |
| Skewness | Skewness of Wavelet Transformed Image |
| Curtosis | Curtosis of Wavelet Transformed Image |
| Entropy | Entropy of Image |
| Class | Target variable (0 or 1) |

### Target Classes

| Class | Description |
|---|---|
| 0 | Genuine Banknote |
| 1 | Forged Banknote |

**Dataset Distribution:**

- Class 0: 762 records
- Class 1: 610 records

**Dataset Shape:** `(1372, 5)`

---

## 🛠️ Technologies & Libraries Used

| Technology | Purpose |
|---|---|
| Python | Programming Language |
| Jupyter Notebook | Development Environment |
| Pandas | Data Loading and Manipulation |
| NumPy | Numerical Operations |
| Matplotlib | Data Visualization |
| Seaborn | Statistical Visualization |
| Scikit-learn | Machine Learning Implementation |

---

## 🤖 Machine Learning Model

### K-Nearest Neighbors (KNN)

KNN is a supervised machine learning algorithm used for classification and regression problems.

In this project, KNN classifies a banknote based on the nearest data points in the training dataset.

**Model Configuration:**

| Parameter | Value |
|---|---|
| Algorithm | K-Nearest Neighbors |
| Number of Neighbors (K) | 5 |
| Task | Binary Classification |
| Test Size | 20% |
| Training Size | 80% |
| Random State | 42 |
| Scaling Method | StandardScaler |

---

## ⚙️ Project Workflow

The following steps were implemented to complete the project:

### 1. Data Loading
- Imported the dataset using Pandas.
- Assigned appropriate column names.
- Loaded the dataset into a DataFrame.

### 2. Exploratory Data Analysis (EDA)
- Displayed the first and last five records.
- Checked dataset shape and information.
- Generated statistical summaries.
- Checked for missing values.
- Analyzed target class distribution.

### 3. Data Preprocessing
- Checked data types and missing values.
- Separated independent and dependent variables.
- Prepared the dataset for model training.

### 4. Feature and Target Separation

- **X:** Variance, Skewness, Curtosis, Entropy
- **y:** Class

### 5. Train-Test Splitting

Used `train_test_split()` to divide the dataset:

- Training Data: 80%
- Testing Data: 20%

Stratified splitting was used to maintain class proportions.

### 6. Feature Scaling

Applied `StandardScaler()` to standardize the numerical features.

This is important because KNN uses distance calculations to identify neighboring data points.

### 7. Model Building & Training

- Imported `KNeighborsClassifier`.
- Initialized the KNN model with `n_neighbors=5`.
- Trained the model using scaled training data.
- Generated predictions using testing data.

### 8. Model Evaluation

Evaluated model performance using `accuracy_score()`.

### 9. Distance Metric Comparison

Experimented with four different distance metrics:

- Minkowski
- Manhattan
- Hamming
- Chebyshev

Compared their classification accuracy to understand the impact of distance calculations on KNN performance.

### 10. Prediction on Unseen Data

Tested the trained model using a new banknote input.

The model successfully predicted the banknote as **Genuine Banknote (Class 0)**.

---

## 📊 Model Performance & Results

The KNN model achieved **100% accuracy** on the test dataset.

### Distance Metric Comparison

| Distance Metric | Accuracy |
|---|---:|
| Minkowski | 100.00% |
| Manhattan | 100.00% |
| Hamming | 48.36% |
| Chebyshev | 100.00% |

### Key Observations

- Minkowski achieved 100% accuracy.
- Manhattan achieved 100% accuracy.
- Chebyshev achieved 100% accuracy.
- Hamming achieved 48.36% accuracy.
- Three distance metrics performed equally well on the test dataset.

**Observation:** Hamming distance is generally more suitable for categorical or binary-valued features. It performed poorly on this continuous numerical dataset.

---

## 🔍 Unseen Data Prediction

The trained KNN model was tested using a new banknote input.

**Input Features:**

```python
[3.6216, 8.6661, -2.8073, -0.44699]
```

**Prediction Output:**

```text
Predicted Class: 0
Result: Genuine Banknote
```

The model successfully classified the sample as a Genuine Banknote.

---

## 💡 Key Learnings

Through this project, I gained practical knowledge of:

- Supervised Machine Learning.
- Binary Classification.
- K-Nearest Neighbors Algorithm.
- Exploratory Data Analysis.
- Data Preprocessing.
- Feature Scaling using StandardScaler.
- Train-Test Splitting.
- Distance Metrics in KNN.
- Model Training and Prediction.
- Model Evaluation using Accuracy Score.
- Prediction on Unseen Data.

---

## 🏁 Conclusion

Successfully implemented a Banknote Authentication Classification System using the K-Nearest Neighbors algorithm.

The model achieved **100% test accuracy** using Minkowski, Manhattan, and Chebyshev distance metrics.

This project helped me understand how KNN works, the importance of feature scaling, and how different distance metrics affect classification performance.

It also provided practical experience in implementing an end-to-end machine learning classification workflow using Python and Scikit-learn.

*Note: The reported accuracy represents performance on the selected test split and does not guarantee the same accuracy on all unseen datasets.*

---

## 📁 Project Structure

```text
Banknote-Authentication-KNN/
│
├── data_banknote_authentication.txt
├── Banknote_Authentication_KNN.ipynb
└── README.md
```

---

## 👨‍💻 Author

**Chintala Sravan Kumar Goud**

B.Tech Graduate | Data Science | Machine Learning Enthusiast

Interested in Data Science, Machine Learning, and Artificial Intelligence.

---

⭐ If you find this project useful, feel free to explore the repository!
