# 🏠 House Price Prediction Using Decision Tree Regressor

[![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![NumPy](https://img.shields.io/badge/NumPy-Numerical%20Computing-013243?logo=numpy&logoColor=white)](https://numpy.org/)
[![Scikit-learn](https://img.shields.io/badge/Scikit--learn-Machine%20Learning-F7931E?logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557C)](https://matplotlib.org/)
[![Seaborn](https://img.shields.io/badge/Seaborn-Visualization-4C72B0)](https://seaborn.pydata.org/)
[![Decision Tree](https://img.shields.io/badge/Algorithm-Decision%20Tree-green)](https://scikit-learn.org/stable/modules/tree.html)

## 📌 Project Overview

This project implements a **Decision Tree Regression Algorithm** to predict house prices based on the area of a property.

A sample dataset containing house areas and their corresponding prices was created manually to understand the working of Decision Tree Regression.

The model learns the relationship between house area and price and predicts the estimated price of a new house.

## 🎯 Objectives

- Understand and implement the Decision Tree Regression algorithm.
- Create and analyze a sample house price dataset.
- Perform exploratory data analysis (EDA).
- Identify the relationship between house area and price.
- Train and evaluate a Decision Tree Regressor.
- Experiment with different tree depths.
- Predict house prices for new inputs.
- Visualize model predictions and decision tree structure.

## 📂 Dataset Information

**Dataset:** Custom-created sample dataset.

**Dataset Shape:** 15 rows × 2 columns.

### Dataset Features

| Feature | Description |
|---|---|
| Area | House area measured in square feet |
| Price | House price measured in lakhs (₹) |

The dataset contains 15 sample records with house areas ranging from 1,000 to 4,500 square feet.

**Target Variable:** Price

*Note: This is an illustrative dataset created for learning purposes, not real-world property market data.*

## ⚙️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## 🔍 Exploratory Data Analysis (EDA)

The following analysis was performed:

- Dataset inspection using `head()`, `info()`, and `describe()`.
- Missing value detection.
- Statistical summary of numerical features.
- Scatter plot to understand the relationship between area and price.
- Correlation analysis.
- Correlation heatmap.
- Boxplot for outlier visualization.

**Key Observation:** House area and price have a very strong positive correlation of approximately 0.99976.

## 🤖 Machine Learning Workflow

1. Create the house price dataset.
2. Convert the dataset into a Pandas DataFrame.
3. Perform data inspection and EDA.
4. Separate independent variable (X) and target variable (y).
5. Split the dataset into training and testing sets (80:20).
6. Build the Decision Tree Regressor.
7. Experiment with different maximum tree depths.
8. Generate predictions.
9. Evaluate model performance using MSE, RMSE, and R² score.
10. Visualize actual and predicted prices.
11. Visualize the trained decision tree.
12. Predict the price of a new house.

## 🌳 Decision Tree Regression Model

**Algorithm:** Decision Tree Regressor

Different maximum tree depth configurations were tested to understand their effect on prediction performance.

### Model Configuration Comparison

| Max Depth | MSE | R² Score |
|---:|---:|---:|
| 1 | 520.7604 | 0.4249 |
| 2 | 198.1412 | 0.7812 |
| 3 | 64.5000 | 0.9288 |
| 5 | 25.0000 | 0.9724 |
| None | 25.0000 | 0.9724 |

**Selected Model Configuration:**

- `max_depth = 5`
- `random_state = 42`

## 📊 Model Performance

The selected Decision Tree Regressor achieved the following evaluation results:

| Evaluation Metric | Score |
|---|---:|
| Mean Squared Error (MSE) | 25.00 |
| Root Mean Squared Error (RMSE) | 5.00 |
| R² Score | **0.9724** |
| R² Percentage | **97.24%** |

### Actual vs Predicted Values

| Actual Price (₹ Lakhs) | Predicted Price (₹ Lakhs) |
|---:|---:|
| 80 | 75 |
| 95 | 100 |
| 25 | 30 |

**Result:** The model achieved an R² score of approximately 97.24% on the test dataset.

## 🔮 New House Price Prediction

The trained Decision Tree model was tested with a new house area.

**Input:**

- House Area: 2,100 sq. ft.

**Predicted House Price:**

- ₹50.00 Lakhs

## 📈 Visualizations

The project includes:

- House Area vs House Price Scatter Plot.
- Correlation Heatmap.
- Boxplot for Outlier Analysis.
- Actual vs Predicted Price Visualization.
- Decision Tree Structure Visualization.

## 📁 Project Structure

```text
Decision-Tree-Regression/
│
├── House_Price_Prediction.ipynb
└── README.md
```

## 🏁 Conclusion

The House Price Prediction project successfully demonstrates the implementation of Decision Tree Regression using Python and Scikit-learn.

Different tree depth configurations were evaluated, and the selected model achieved an R² score of **97.24%** with an RMSE of ₹5 Lakhs.

The model successfully predicted a house price of ₹50 Lakhs for a new property with an area of 2,100 square feet.

This project improved my understanding of regression algorithms, decision tree structure, model evaluation metrics, and prediction techniques.

*Note: Since the dataset contains only 15 manually created records, the results are intended for educational purposes and should not be interpreted as reliable real-estate price predictions.*

## 👨‍💻 Author

**Chintala Sravan Kumar Goud**

Machine Learning | Data Science | Python

---

⭐ If you find this project useful, feel free to explore the repository and share your feedback!
