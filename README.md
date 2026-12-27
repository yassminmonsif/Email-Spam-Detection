# Email Spam Detection Using Machine Learning

## Project Overview

This project implements a machine learning approach for classifying text messages as **Spam** or **Ham (Legitimate Messages)**.

It uses Natural Language Processing (NLP) techniques and a Multinomial Naive Bayes classifier to identify unwanted messages.

## Dataset

- Total records: 5,572 messages.
- Target categories: Spam and Ham.
- Duplicate records identified: 403.
- The dataset contains message text and category labels.

## Technologies & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- NLP
- CountVectorizer
- Multinomial Naive Bayes
- WordCloud

## Project Workflow

### 1. Data Exploration
- Examining dataset structure and dimensions.
- Checking missing and duplicate values.
- Exploring message categories.

### 2. Data Cleaning
- Renaming dataset columns.
- Removing unused columns.
- Creating a binary target variable:
  - Spam = 1
  - Ham = 0

### 3. Exploratory Data Analysis
- Visualizing Spam vs. Ham distribution.
- Generating a WordCloud to identify frequently used words in spam messages.

### 4. Feature Extraction
Using CountVectorizer to convert text messages into numerical features suitable for machine learning.

### 5. Model Training
- Splitting the dataset into training and testing sets (75% / 25%).
- Building a Scikit-learn Pipeline.
- Training a Multinomial Naive Bayes classifier.

### 6. Model Evaluation
The model is evaluated using:
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix
- ROC Curve and ROC-AUC

### 7. Spam Detection
A `detect_spam()` function classifies new text messages as Spam or Ham.

## Model Architecture

The classification pipeline consists of:

1. CountVectorizer: Converts text into numerical feature vectors.
2. Multinomial Naive Bayes: Performs text classification.

## How to Run

1. Clone this repository.
2. Install the required Python libraries.
3. Open the Jupyter Notebook.
4. Ensure the dataset path is correctly configured.
5. Run the notebook cells sequentially.

## Author

**Yassmin Abd El Monsif**

## Attribution

This repository is presented as a learning and adaptation project. The original notebook contains its source attribution and should be credited accordingly.
