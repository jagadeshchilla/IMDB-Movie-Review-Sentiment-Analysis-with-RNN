# IMDB Movie Review Sentiment Analysis with RNN

![Python](https://img.shields.io/badge/Python-3.7%2B-blue)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.0%2B-orange)
![Streamlit](https://img.shields.io/badge/Streamlit-1.0%2B-red)
![License](https://img.shields.io/badge/License-MIT-green)

## 📋 Project Overview

This project implements a Simple RNN (Recurrent Neural Network) model for sentiment analysis on IMDB movie reviews. The model is capable of classifying movie reviews as either positive or negative, making it a binary classification task.

## 🌐 Live Demo

Try out the live application here: [IMDB Sentiment Analysis Demo](https://imdb-movie-review-sentiment-analysis-with-rnn-gfsfynq6ardanypm.streamlit.app/)

## 🚀 Features

- Pre-trained RNN model for sentiment analysis
- Interactive web interface using Streamlit
- Real-time prediction capabilities
- Support for custom review input
- Prediction score visualization

## 💻 Technology Stack

- **Python**: Core programming language
- **TensorFlow**: Deep learning framework
- **Streamlit**: Web application framework
- **NumPy**: Numerical computing
- **Pandas**: Data manipulation
- **Scikit-learn**: Machine learning utilities

## 📦 Installation

1. Clone the repository
2. Install the required packages:

```bash
pip install -r requirements.txt
```

## 🛠️ Project Structure

```
simple_rnn_imdb/
├── main.py              # Streamlit web application
├── prediction.ipynb     # Jupyter notebook for predictions
├── embedding.ipynb     # Embedding visualization notebook
├── simplernn.ipynb    # Model training notebook
├── requirements.txt    # Project dependencies
├── simple_rnn_imdb.h5 # Pre-trained model
└── README.md          # Project documentation
```

## 🔧 Usage

1. Run the Streamlit application:
```bash
streamlit run main.py
```

2. Enter your movie review in the text area
3. Click "Classify" to get the sentiment prediction

## 📊 Model Details

The project uses a Simple RNN architecture with the following features:
- Pre-trained on IMDB dataset
- Word embeddings for text representation
- Binary classification (Positive/Negative)
- Sequence padding for consistent input size


