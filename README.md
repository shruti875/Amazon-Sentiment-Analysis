# Amazon Product Review Sentiment Analysis

## Project Overview

This project was developed as Task 4 of my Data Analytics Internship at EliteTech Intern.

The objective is to analyze Amazon customer reviews using Natural Language Processing (NLP) and machine learning to classify customer sentiments as positive or negative.

## Tools and Technologies

- Python
- Google Colab
- Pandas and NumPy
- NLTK
- Scikit-learn
- Matplotlib and Seaborn
- WordCloud
- Joblib

## Dataset

**Source:** UCI Machine Learning Repository – Sentiment Labelled Sentences

- Total original reviews: 1,000
- Positive reviews: 500
- Negative reviews: 500
- Sentiment labels: 0 (Negative), 1 (Positive)

## Project Workflow

1. Dataset loading
2. Missing value and duplicate removal
3. Text preprocessing
4. Exploratory data analysis
5. Sentiment distribution visualization
6. Word cloud generation
7. TF-IDF feature extraction
8. Train-test splitting
9. Logistic Regression model training
10. Model evaluation
11. Custom review prediction
12. Model serialization

## Text Preprocessing

- Lowercase conversion
- Special character removal
- Stopword removal
- Lemmatization
- Negation preservation

## Machine Learning Model

Logistic Regression is used for binary sentiment classification.

- Training data: 80%
- Testing data: 20%
- Feature extraction: TF-IDF
- N-gram range: (1, 2)
- Maximum features: 5,000

## Model Evaluation

The model is evaluated using:

- Accuracy
- Precision
- Recall
- F1 Score
- Classification Report
- Confusion Matrix

## Key Features

- Automated sentiment classification
- Customer review visualization
- Custom review prediction
- Reusable trained model
- Saved TF-IDF vectorizer

## Business Applications

- Customer feedback analysis
- Product improvement
- Customer satisfaction monitoring
- Brand reputation management
- Data-driven business decisions

## Project Files

| File | Description |
|---|---|
| Amazon_Sentiment_Analysis.ipynb | Complete project notebook |
| sentiment_model.pkl | Trained classification model |
| tfidf_vectorizer.pkl | Saved TF-IDF vectorizer |
| README.md | Project documentation |

## Limitations

The model uses a relatively small dataset and supports binary sentiment classification. It may struggle with sarcasm, ambiguous reviews and unfamiliar vocabulary.

## Conclusion

This project demonstrates how NLP and machine learning can transform unstructured customer reviews into meaningful business insights.

## Author

**Shruti**

Data Analytics Intern | EliteTech Intern

