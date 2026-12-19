# SMS Spam Detection using Machine Learning

## Project Overview

This project focuses on building a machine learning model that identifies whether an SMS message is Spam or Ham (a legitimate message).

The project uses Natural Language Processing (NLP) techniques and two machine learning algorithms to classify messages based on their text content.

## Technologies Used

- Python
- Pandas
- Scikit-learn
- Regular Expressions
- TF-IDF Vectorization
- Naive Bayes
- Logistic Regression
- Google Colab

## Project Workflow

### 1. Data Preprocessing
- Converted messages into lowercase.
- Removed punctuation using regular expressions.
- Created a separate column containing cleaned messages.
- Identified the most frequently occurring words in Spam and Ham messages.

### 2. Feature Extraction
- Split the dataset into 80% training and 20% testing data.
- Used stratified sampling to maintain class proportions.
- Applied TF-IDF vectorization to convert text into numerical features.
- Fitted the vectorizer only on training data.

### 3. Model Training

Implemented two machine learning algorithms:

**Multinomial Naive Bayes**
- Uses probability-based classification.
- Suitable for text classification tasks.

**Logistic Regression**
- Learns patterns from numerical text features.
- Classifies messages into Spam or Ham.

### 4. Model Evaluation

Evaluated both models using:

- Precision
- Recall
- F1-score

The evaluation focused particularly on the Spam class.

### 5. Error Analysis

Identified five incorrectly classified messages and examined possible reasons, including:
- Ambiguous wording.
- Unfamiliar vocabulary.
- Misleading keywords.
- Similar language patterns between Spam and Ham messages.

### 6. Prediction Function

Created a `predict(message)` function to classify new SMS messages.

Tested it using three self-written messages.

| Test Message | Prediction |
|---|---|
| Congratulations! You have won a free prize. Claim now! | Spam |
| Hey, are you coming to college tomorrow? | Ham |
| Your appointment is confirmed for tomorrow. | Ham |

## Key Learnings

- Text preprocessing and cleaning.
- Understanding NLP fundamentals.
- TF-IDF feature extraction.
- Training machine learning classification models.
- Evaluating models using precision, recall and F1-score.
- Analysing incorrect predictions.
- Building a prediction function for new messages.

## How to Run

1. Clone this repository.
2. Open the notebook in Google Colab or Jupyter Notebook.
3. Place `sms_messages.csv` in the appropriate working directory.
4. Run the notebook cells sequentially.

## Project Outcome

Successfully implemented an SMS Spam Detection system using two machine learning algorithms and tested its ability to classify new messages.

---
