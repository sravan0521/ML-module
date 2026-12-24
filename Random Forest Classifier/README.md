# 🌸 Iris Species Prediction Using Random Forest Classifier

[![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![NumPy](https://img.shields.io/badge/NumPy-Numerical%20Computing-013243?logo=numpy&logoColor=white)](https://numpy.org/)
[![Scikit-learn](https://img.shields.io/badge/Scikit--learn-Machine%20Learning-F7931E?logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557C)](https://matplotlib.org/)
[![Seaborn](https://img.shields.io/badge/Seaborn-Visualization-4C72B0)](https://seaborn.pydata.org/)
[![Random Forest](https://img.shields.io/badge/Algorithm-Random%20Forest-green)](https://scikit-learn.org/stable/modules/ensemble.html#forest)

## 📌 Project Overview

This project implements a **Random Forest Classification Algorithm** to predict Iris flower species based on their physical measurements.

The model classifies flowers into three categories:

- Setosa
- Versicolor
- Virginica

The project covers the complete machine learning workflow, including data collection, exploratory data analysis, feature selection, model training, evaluation, hyperparameter experimentation, prediction, and model persistence.

## 🎯 Objectives

- Understand and implement the Random Forest Classification algorithm.
- Perform exploratory data analysis on the Iris dataset.
- Identify important features influencing flower classification.
- Experiment with different Random Forest configurations.
- Evaluate model performance using classification metrics.
- Save and load the trained machine learning model.
- Predict the species of a new flower using its measurements.

## 📂 Dataset Information

**Dataset:** Iris Dataset (Scikit-learn)

**Dataset Shape:** 150 rows × 5 columns initially.

After removing one duplicate record, the final dataset contains 149 rows and 5 columns.

### Input Features

| Feature | Description |
|---|---|
| Sepal Length | Length of the sepal in cm |
| Sepal Width | Width of the sepal in cm |
| Petal Length | Length of the petal in cm |
| Petal Width | Width of the petal in cm |

**Target Variable:** Species

### Species Distribution

| Species | Records |
|---|---:|
| Setosa | 50 |
| Versicolor | 50 |
| Virginica | 49 |

## ⚙️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Jupyter Notebook

## 🔍 Exploratory Data Analysis (EDA)

The following analysis was performed:

- Dataset inspection using `head()`, `info()`, and `describe()`.
- Missing value detection.
- Duplicate record identification and removal.
- Species distribution analysis.
- Feature distribution visualization.
- Pairplot analysis.
- Correlation heatmap.
- Feature importance visualization.

## 🤖 Machine Learning Workflow

1. Load the Iris dataset.
2. Convert the dataset into a Pandas DataFrame.
3. Perform data cleaning and EDA.
4. Separate independent features (X) and target variable (y).
5. Split the dataset into training and testing sets (80:20).
6. Train the Random Forest Classifier.
7. Generate predictions.
8. Evaluate the model using accuracy, precision, recall, and F1-score.
9. Compare different Random Forest configurations.
10. Select the best-performing configuration.
11. Save and load the trained model.
12. Predict the species of a new flower.

## 🌳 Random Forest Model

**Algorithm:** Random Forest Classifier

Initial model configuration:

- Number of estimators: 100
- Random state: 42

### Model Configuration Comparison

| No. | Estimators | Max Depth | Criterion | Accuracy |
|---:|---:|---:|---|---:|
| 1 | 50 | 3 | Gini | 96.67% |
| 2 | 100 | 5 | Gini | 96.67% |
| 3 | 150 | 10 | Gini | 93.33% |
| 4 | 200 | None | Entropy | 93.33% |
| 5 | 100 | None | Log Loss | 93.33% |

**Selected Model Configuration:**

- `n_estimators = 100`
- `max_depth = 5`
- `criterion = 'gini'`
- `random_state = 42`

## 📊 Model Performance

The selected Random Forest model achieved:

### Evaluation Metrics

| Metric | Score |
|---|---:|
| Accuracy | **96.67%** |
| Precision (Macro Avg) | 96.67% |
| Recall (Macro Avg) | 96.67% |
| F1-Score (Macro Avg) | 96.67% |

### Classification Report

| Species | Precision | Recall | F1-Score |
|---|---:|---:|---:|
| Setosa | 1.00 | 1.00 | 1.00 |
| Versicolor | 1.00 | 0.90 | 0.95 |
| Virginica | 0.91 | 1.00 | 0.95 |

### Confusion Matrix

| Actual / Predicted | Setosa | Versicolor | Virginica |
|---|---:|---:|---:|
| Setosa | 10 | 0 | 0 |
| Versicolor | 0 | 9 | 1 |
| Virginica | 0 | 0 | 10 |

**Result:** The model correctly classified 29 out of 30 test samples.

## 📈 Feature Importance Analysis

| Feature | Importance |
|---|---:|
| Petal Width | 44.08% |
| Petal Length | 41.71% |
| Sepal Length | 11.44% |
| Sepal Width | 2.77% |

**Key Insight:** Petal width and petal length are the most influential features in predicting Iris flower species.

## 🔮 New Flower Prediction

The trained model was tested using a new flower sample.

**Input Measurements:**

- Sepal Length: 5.1 cm
- Sepal Width: 3.5 cm
- Petal Length: 1.4 cm
- Petal Width: 0.2 cm

**Predicted Species:** Setosa

## 💾 Model Saving and Loading

The trained model was successfully saved and loaded using Joblib.

**Saved Model File:**

`best_iris_random_forest_model.pkl`

The loaded model was tested successfully and generated the expected prediction.

## 📁 Project Structure

```text
Iris-Species-Prediction/
│
├── Iris_Species_Prediction.ipynb
├── best_iris_random_forest_model.pkl
└── README.md
```

## 🏁 Conclusion

The Iris Species Prediction project successfully demonstrates the implementation of Random Forest Classification for a multi-class classification problem.

After experimenting with different model configurations, the selected Random Forest model achieved **96.67% accuracy** on the test dataset.

Feature importance analysis identified petal width and petal length as the most significant features for species classification.

The model was also successfully saved, loaded, and tested with new flower measurements.

This project strengthened my understanding of machine learning classification, model evaluation, feature importance, and model persistence.

## 👨‍💻 Author

**Chintala Sravan Kumar Goud**

Machine Learning | Data Science | Python

---

⭐ If you find this project useful, feel free to explore the repository and share your feedback!
