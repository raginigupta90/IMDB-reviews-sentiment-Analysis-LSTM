# IMDB Reviews Sentiment Analysis using LSTM
This project performs sentiment analysis on IMDB movie reviews using a Long Short-Term Memory (LSTM) network. It classifies reviews as positive or negative based on their textual content.

# Features

Sentiment classification of IMDB movie reviews

Preprocessing of text (tokenization, padding, stopword removal)

Word embeddings for better context understanding

LSTM model for sequential data handling

Accuracy and loss visualization

Technologies Used

Python

TensorFlow / Keras – Model building (LSTM)

NumPy, Pandas – Data handling

Matplotlib, Seaborn – Visualization

# Installation

Clone this repository:

git clone https://github.com/yourusername/imdb-sentiment-lstm.git
cd imdb-sentiment-lstm


Install required dependencies:

pip install -r requirements.txt

# Usage

Download the IMDB dataset (Keras provides it by default).

Run the training script:

python imdb_lstm.py


The model will train and display accuracy/loss graphs.

Test the model with custom reviews:

review = "The movie was fantastic! A must-watch."
print(predict_sentiment(review))

Dataset

IMDB Movie Reviews dataset (50,000 labeled reviews: 25k positive, 25k negative)

Pre-tokenized and split into training/testing sets.

# Output Example

Input: "The movie was terrible and boring."

Predicted Sentiment: Negative

# Future Enhancements

Deploy as a web or mobile app

Add support for multi-class sentiment (e.g., neutral, mixed)

Integrate attention mechanism for better word importance tracking
