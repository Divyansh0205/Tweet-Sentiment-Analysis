# Tweet Sentiment Analysis

This project performs sentiment analysis on tweets using Natural Language Processing (NLP) techniques and machine learning classification.

## Objective
To classify tweets into positive or negative sentiments by processing textual data and extracting meaningful features.

## Workflow
1. **Text Preprocessing**: Cleaning text (regex), removing stopwords, tokenization, and stemming using NLTK.
2. **Feature Extraction**: Using `TfidfVectorizer` to convert text into numerical vectors.
3. **Modeling**: Training a `MultinomialNB` (Naive Bayes) classifier to predict sentiments.
4. **Evaluation**: Assessing performance using accuracy score and classification reports.

## Technologies Used
- Python
- Pandas
- NLTK (Natural Language Toolkit)
- Scikit-Learn
- TQDM
- Joblib
