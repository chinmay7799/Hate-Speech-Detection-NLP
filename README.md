# Hate Speech Detection using NLP

## Overview
This project implements a Hate Speech Detection system using Natural Language Processing (NLP) techniques and Machine Learning. The text is preprocessed, converted into numerical features using Bag-of-Words (BoW) and TF-IDF, and classified using the Naive Bayes algorithm.

## Features
- Text preprocessing using NLTK
- Tokenization
- Stopword removal
- Lemmatization
- Bag-of-Words (BoW)
- TF-IDF vectorization
- Naive Bayes classification
- Prediction generation for unseen text

## Technologies Used
- Python
- Pandas
- NLTK
- Scikit-learn
- Matplotlib

## Project Workflow
1. Load the dataset.
2. Preprocess the text.
3. Generate BoW and TF-IDF features.
4. Train the Naive Bayes classifier.
5. Predict hate speech labels for test data.
6. Save predictions to CSV files.

## Installation

Install the required dependencies:

```bash
pip install -r requirements.txt
```

## Dataset

The dataset is not included in this repository.

Place the required dataset files in the project directory before running the notebook.

## Output

The notebook generates:
- Processed text
- Class distribution visualization
- Predictions on test data
- Classification reports

## Author

Chinmay Chaudhari
