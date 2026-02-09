# IMDB Movie Review Sentiment Analysis

## Project Overview

This project implements a complete Natural Language Processing (NLP)
pipeline to perform sentiment analysis on the IMDB Movie Review dataset.
The objective is to classify movie reviews as either positive or
negative using multiple feature engineering techniques and machine
learning models.

The project also compares the performance of different text
representation methods to understand how feature engineering impacts
model accuracy.

------------------------------------------------------------------------

## Dataset Information

### Primary Dataset Used

-   Name: IMDB Movie Review Dataset
-   Source: Kaggle
-   Link:
    https://www.kaggle.com/datasets/lakshmi25npathi/imdb-dataset-of-50k-movie-reviews
-   Size: \~50,000 labeled reviews
-   Labels: positive / negative

This dataset is not uploaded to the GitHub repository due to file size
limitations.\
Please download it manually from Kaggle and place it inside the project
directory before running the code.

------------------------------------------------------------------------

## Pretrained Models and External Resources

Some parts of the project (such as advanced NLP or embedding
experiments) may require external pretrained models. These are not
included in the repository because they are large files.

### 1. GloVe Embeddings (Optional)

-   Name: GloVe 6B (100d recommended)
-   Source: Stanford NLP
-   Link: https://nlp.stanford.edu/projects/glove/
-   File: glove.6B.100d.txt
-   Size: \~350 MB

Download manually and place inside the project folder if using embedding
experiments.

### 2. spaCy English Model

-   Model: en_core_web_sm
-   Install using: python -m spacy download en_core_web_sm

------------------------------------------------------------------------

## Project Workflow

1.  Text preprocessing (cleaning, normalization, stopword removal)
2.  Feature engineering using:
    -   Bag of Words (BoW)
    -   TF-IDF
    -   TF-IDF with n-grams (bigrams)
3.  Model training using Logistic Regression
4.  Performance comparison based on accuracy
5.  Evaluation and analysis

------------------------------------------------------------------------

## Feature Engineering Techniques

### 1. Bag of Words (BoW)

Converts text into word frequency vectors.

### 2. TF-IDF

Measures word importance relative to the entire dataset.

### 3. TF-IDF with Bigrams

Captures meaningful word pairs such as "not good" or "very bad" to
improve sentiment detection.

------------------------------------------------------------------------

## Model Used

-   Logistic Regression
-   Train-test split: 80-20
-   Evaluation metric: Accuracy score

------------------------------------------------------------------------

## Technologies Used

-   Python
-   scikit-learn
-   pandas
-   NumPy
-   NLTK
-   spaCy
-   matplotlib (for visualization)

------------------------------------------------------------------------

## How to Run

1.  Install dependencies: pip install -r requirements.txt

2.  Download required dataset and (optional) pretrained embeddings.

3.  Run the main script: python main.py

------------------------------------------------------------------------

## Repository Notes

Large datasets and pretrained models are intentionally excluded from
this repository to comply with GitHub size limits.\
Please download them manually from the official sources mentioned above.

------------------------------------------------------------------------

## Future Improvements

-   Implement deep learning models such as LSTM or BERT
-   Deploy the model using Streamlit
-   Add explainability techniques
-   Extend to multi-class sentiment classification

------------------------------------------------------------------------

## Author

This project was developed as part of an academic NLP module and
demonstrates practical implementation of text preprocessing, feature
engineering, and machine learning for sentiment analysis.
