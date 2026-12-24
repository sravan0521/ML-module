# 🏥 Medical Insurance Cost Prediction Using Linear Regression

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Linear_Regression-Regression-green?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" />
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" />
  <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" />
  <img src="https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Seaborn-EDA-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Jupyter-Notebook-orange?style=for-the-badge&logo=jupyter&logoColor=white" />
</p>

**[Python](https://www.python.org/) | [Linear Regression](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LinearRegression.html) | [Scikit-learn](https://scikit-learn.org/) | [Pandas](https://pandas.pydata.org/) | [NumPy](https://numpy.org/) | [Matplotlib](https://matplotlib.org/) | [Seaborn](https://seaborn.pydata.org/)**

---

### 📌 Project Overview

This project implements a **Linear Regression Machine Learning Algorithm** to predict individual medical insurance charges based on personal and lifestyle information such as age, gender, BMI, number of children, smoking status, and residential region.

The main objective is to understand and implement the complete Linear Regression workflow, from data preprocessing and exploratory data analysis to model evaluation and prediction on unseen data.

### 🛠️ Technologies & Tools

- **Programming Language:** Python
- **Environment:** Jupyter Notebook
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn
- **Machine Learning:** Scikit-learn
- **Algorithm:** Linear Regression
- **Data Preprocessing:** One-Hot Encoding
- **Data Splitting:** Train-Test Split (80:20)
- **Evaluation Metrics:** MAE, MSE, RMSE, R² Score

### 📂 Dataset Information

**Dataset:** Medical Cost Personal Dataset

**Source:** [Kaggle – Medical Insurance Cost Dataset](https://www.kaggle.com/datasets/mirichoi0218/insurance)

The dataset contains information about individuals and their medical insurance charges.

| Feature | Description |
|---|---|
| age | Age of the individual |
| sex | Gender |
| bmi | Body Mass Index |
| children | Number of children |
| smoker | Smoking status |
| region | Residential region |
| charges | Medical insurance charges (Target) |

**Dataset Details:**
- Original Records: 1,338
- Duplicate Records Removed: 1
- Final Records: 1,337
- Total Features: 6
- Target Variable: `charges`

### ⚙️ Project Workflow

1. **Data Collection:** Downloaded and loaded the medical insurance dataset using Pandas.
2. **Data Exploration:** Examined dataset shape, columns, data types, and statistical summaries.
3. **Data Cleaning:** Checked and handled missing values and duplicate records.
4. **Exploratory Data Analysis (EDA):** Analyzed insurance charge distributions, correlations, smoking status, and age relationships using visualizations.
5. **Categorical Encoding:** Applied One-Hot Encoding using `pd.get_dummies()` with `drop_first=True`.
6. **Feature Selection:** Separated independent variables (X) and dependent variable (y).
7. **Train-Test Split:** Divided the dataset into 80% training and 20% testing data.
8. **Model Building:** Implemented Linear Regression using Scikit-learn.
9. **Model Training:** Trained the model using the training dataset.
10. **Prediction:** Predicted insurance charges on the testing dataset.
11. **Model Evaluation:** Evaluated performance using regression metrics.
12. **Model Interpretation:** Analyzed model coefficients and intercept.
13. **Visualization:** Compared actual and predicted insurance charges.
14. **New Data Prediction:** Tested the trained model using an unseen individual record.

### 🤖 Machine Learning Model

**Algorithm:** Linear Regression

The model learns the relationship between independent features and medical insurance charges to predict continuous numerical values.

**Training and Testing Split:**
- Training Records: 1,069
- Testing Records: 268

### 📊 Model Evaluation Results

The trained Linear Regression model achieved the following results:

| Evaluation Metric | Score |
|---|---:|
| Mean Absolute Error (MAE) | 4,177.05 |
| Mean Squared Error (MSE) | 35,478,020.68 |
| Root Mean Squared Error (RMSE) | 5,956.34 |
| R² Score | 0.8069 |

**Model Performance:** The model achieved an R² score of approximately **80.69%**, indicating that it explains around 80.69% of the variation in medical insurance charges on the test dataset.

### 📈 Key Insights

- Smoking status has the strongest positive coefficient in the trained model.
- Age and BMI have positive relationships with predicted insurance charges.
- The number of children also has a positive coefficient.
- The model explains approximately 80.69% of the variation in the target variable.
- The model can predict continuous medical insurance charges for unseen data.

### 🔍 New Data Prediction

The trained model was tested using a new individual record.

**Input Details:**

| Feature | Value |
|---|---:|
| Age | 30 |
| BMI | 25.5 |
| Children | 1 |
| Sex | Female |
| Smoker | No |
| Region | Southeast |

**Predicted Insurance Charges:**

**4,174.65**

### 📉 Visualizations

The project includes the following visualizations:

- Insurance Charges Distribution
- Numerical Feature Correlation Heatmap
- Insurance Charges by Smoking Status
- Age vs Insurance Charges
- Actual vs Predicted Scatter Plot
- Actual vs Predicted Line Graph

### 🎯 Conclusion

This project demonstrates the practical implementation of **Linear Regression** for solving a real-world regression problem.

Through data preprocessing, exploratory data analysis, categorical encoding, model training, and evaluation, the model achieved an R² score of 80.69%.

The project helped develop a better understanding of regression algorithms, prediction techniques, model evaluation metrics, and the relationship between input features and continuous numerical target variables.

---

### 👨‍💻 Author

**Sravan Kumar Goud**

**Project:** Medical Insurance Cost Prediction using Linear Regression
