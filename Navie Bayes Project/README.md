# 🍽️ Restaurant Review Sentiment Classification using Naive Bayes

<p align="center">
  <a href="https://www.python.org/"><img src="https://img.shields.io/badge/Python-3.11-blue?logo=python&logoColor=white" /></a>
  <a href="https://scikit-learn.org/"><img src="https://img.shields.io/badge/Scikit--Learn-ML-orange?logo=scikitlearn&logoColor=white" /></a>
  <a href="https://www.nltk.org/"><img src="https://img.shields.io/badge/NLTK-NLP-green" /></a>
  <a href="https://pandas.pydata.org/"><img src="https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas" /></a>
  <a href="https://numpy.org/"><img src="https://img.shields.io/badge/NumPy-Numerical%20Computing-013243?logo=numpy" /></a>
  <a href="https://www.gradio.app/"><img src="https://img.shields.io/badge/Gradio-Deployment-orange?logo=gradio" /></a>
</p>

<p align="center">
  <a href="https://scikit-learn.org/stable/modules/naive_bayes.html"><img src="https://img.shields.io/badge/Algorithm-Naive%20Bayes-blueviolet" /></a>
  <a href="https://scikit-learn.org/stable/modules/generated/sklearn.feature_extraction.text.CountVectorizer.html"><img src="https://img.shields.io/badge/Feature%20Extraction-CountVectorizer-blue" /></a>
  <a href="https://scikit-learn.org/stable/modules/generated/sklearn.feature_extraction.text.TfidfVectorizer.html"><img src="https://img.shields.io/badge/Feature%20Extraction-TF--IDF-lightgrey" /></a>
  <img src="https://img.shields.io/badge/Model%20Accuracy-81.5%25-success" />
</p>

## 📌 Project Overview

This project focuses on **Restaurant Review Sentiment Classification** using Natural Language Processing (NLP) and Machine Learning.

The objective is to classify restaurant reviews into two sentiment categories:

- **Positive (1):** Reviews expressing satisfaction with restaurant services, food quality, and overall experience.
- **Negative (0):** Reviews expressing dissatisfaction with food, service, or restaurant experience.

Three Naive Bayes models were implemented and evaluated using different text feature extraction techniques to identify the best-performing model.

## 🎯 Project Objectives

- Understand and implement Naive Bayes classification algorithms.
- Perform text preprocessing and cleaning using NLP techniques.
- Convert textual reviews into numerical features.
- Build and compare multiple Naive Bayes models.
- Evaluate model performance using classification metrics.
- Save and load the trained model.
- Deploy the best-performing model using Gradio.

## 📂 Dataset Information

**Dataset:** Restaurant Reviews Dataset

**File:** `Reviews_data.csv`

| Attribute | Description |
|---|---|
| Review | Restaurant customer review |
| Liked | Sentiment label (1 = Positive, 0 = Negative) |

**Dataset details:**
- Original records: 1,000
- Duplicate records removed: 4
- Final records: 996
- Positive reviews: 500
- Negative reviews: 496

## ⚙️ Technologies & Libraries

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| NLTK | Text preprocessing |
| Scikit-learn | Machine learning and evaluation |
| CountVectorizer | Bag-of-Words feature extraction |
| TfidfVectorizer | TF-IDF feature extraction |
| Joblib | Model serialization |
| Gradio | Interactive model deployment |

## 🔄 Project Workflow

1. **Data Collection:** Load the restaurant reviews dataset.
2. **Exploratory Data Analysis:** Examine dataset structure, class distribution, missing values, duplicates, and review lengths.
3. **Text Preprocessing:**
   - Convert text to lowercase.
   - Remove punctuation, numbers, and special characters.
   - Remove stopwords while preserving negation words.
   - Apply stemming using Porter Stemmer.
4. **Feature Extraction:**
   - CountVectorizer
   - TF-IDF Vectorizer
   - Binary CountVectorizer
5. **Train-Test Split:** 80% training and 20% testing with stratification.
6. **Model Building:** Train three Naive Bayes classifiers.
7. **Model Evaluation:** Compare Accuracy, Precision, Recall, F1 Score, and Confusion Matrix.
8. **Model Selection:** Select the best-performing model.
9. **Model Saving:** Save the trained model and vectorizer using Joblib.
10. **Deployment:** Create an interactive Gradio application.

## 🤖 Machine Learning Models Implemented

### 1. Multinomial Naive Bayes with CountVectorizer
Uses word-frequency counts to classify restaurant reviews.

### 2. Multinomial Naive Bayes with TF-IDF
Uses TF-IDF weighted features to classify reviews based on word importance.

### 3. Bernoulli Naive Bayes with Binary CountVectorizer
Uses binary word-presence features to classify reviews.

## 📊 Model Evaluation Results

The following results were obtained on the test dataset:

| Model | Accuracy | Precision | Recall | F1 Score |
|---|---:|---:|---:|---:|
| MultinomialNB + CountVectorizer | **81.50%** | **80.58%** | 83.00% | **81.77%** |
| MultinomialNB + TF-IDF | 80.50% | 78.50% | 84.00% | 81.16% |
| BernoulliNB + Binary CountVectorizer | 79.50% | 77.06% | 84.00% | 80.38% |

### 🏆 Best Model

**Multinomial Naive Bayes with CountVectorizer**

- Accuracy: 81.50%
- Precision: 80.58%
- Recall: 83.00%
- F1 Score: 81.77%

Based on the evaluation results, MultinomialNB with CountVectorizer was selected as the final model.

## 📈 Confusion Matrix Results

| Model | True Negative | False Positive | False Negative | True Positive |
|---|---:|---:|---:|---:|
| MultinomialNB + CountVectorizer | 80 | 20 | 17 | 83 |
| MultinomialNB + TF-IDF | 77 | 23 | 16 | 84 |
| BernoulliNB | 75 | 25 | 16 | 84 |

## 💾 Model Saving and Loading

The selected model and fitted vectorizer were saved using Joblib.

```python
import joblib

joblib.dump(mnb_cv, "naive_bayes_model.pkl")
joblib.dump(cv, "count_vectorizer.pkl")
```

Loading the saved artifacts:

```python
loaded_model = joblib.load("naive_bayes_model.pkl")
loaded_vectorizer = joblib.load("count_vectorizer.pkl")
```

## 🚀 Gradio Deployment

The best-performing model was deployed using Gradio to create an interactive sentiment prediction interface.

**Application features:**
- Enter any restaurant review.
- Predict Positive or Negative sentiment.
- Display negative sentiment probability.
- Display positive sentiment probability.

The deployment was launched directly from the Jupyter Notebook using:

```python
demo.launch(share=True)
```

## 🧪 Sample Predictions

| Restaurant Review | Predicted Sentiment | Positive Probability |
|---|---|---:|
| The food was amazing and the service was excellent. | Positive | 99.20% |
| The food was terrible and the staff was rude. | Negative | 5.84% |
| I really enjoyed the atmosphere and delicious food. | Positive | 99.75% |
| The restaurant was dirty and the food was tasteless. | Negative | 6.30% |
| Amazing experience! I will definitely visit again. | Positive | 98.45% |

All five sample reviews were classified as expected.

## 📁 Project Structure

```text
Restaurant_Review_Sentiment/
│
├── Reviews_data.csv
├── Restaurant_Review_Sentiment.ipynb
├── naive_bayes_model.pkl
├── count_vectorizer.pkl
└── README.md
```

## 📚 Key Learnings

- Understanding Bayes' Theorem and Naive Bayes classification.
- Text preprocessing using NLTK.
- Stopword removal and stemming.
- Bag-of-Words and TF-IDF feature extraction.
- Implementing MultinomialNB and BernoulliNB.
- Model evaluation and comparison.
- Confusion matrix interpretation.
- Saving and loading ML models using Joblib.
- Deploying machine learning applications using Gradio.

## 🔮 Future Improvements

- Increase dataset size for better generalization.
- Experiment with additional NLP preprocessing techniques.
- Perform hyperparameter tuning.
- Explore advanced machine learning and deep learning models.
- Improve classification performance on mixed-sentiment reviews.

## 👨‍💻 Author

**Chintala Sravan Kumar Goud**

B.Tech – Data Science

Interested in Data Science, Machine Learning, Artificial Intelligence, and Natural Language Processing.

---

⭐ If you find this project useful, consider giving this repository a star!
