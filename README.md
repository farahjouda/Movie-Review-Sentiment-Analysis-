#  Movie Review Sentiment Analysis using NLP

##  Overview

This project implements a Natural Language Processing (NLP) pipeline for movie review sentiment analysis. The system classifies IMDb movie reviews as **Positive** or **Negative** using both Machine Learning and Deep Learning techniques. It also provides an interactive Gradio interface for real-time sentiment prediction.

##  Features

* Text preprocessing (cleaning, stopword removal, lemmatization)
* TF-IDF feature extraction
* Multiple classification models
* Model performance comparison
* Real-time sentiment prediction using Gradio

##  Dataset

* **Dataset:** IMDb Movie Reviews Dataset
* **Source:** Kaggle
* **Size:** 50,000 labeled movie reviews
* **Classes:** Positive / Negative

##  Technologies Used

* Python
* Pandas
* NumPy
* NLTK
* Scikit-learn
* TensorFlow
* Keras
* Gradio
* Matplotlib
* Seaborn

##  Models Implemented

| Model               | Accuracy  |
| ------------------- | --------- |
| Logistic Regression | **88.9%** |
| Random Forest       | 85.09%    |
| LSTM                | 87.84%    |

##  Workflow

1. Data preprocessing
2. Text vectorization using TF-IDF
3. Model training
4. Model evaluation
5. Real-time prediction with Gradio

##  Results

Logistic Regression achieved the highest accuracy (**88.9%**) on the IMDb dataset, while the LSTM model demonstrated strong deep learning performance for sentiment classification.

##  Future Improvements

* Fine-tune hyperparameters
* Implement transformer-based models (BERT)
* Add multilingual sentiment analysis
* Deploy the project as a cloud-based web application

##  Author

Farah Jouda

Bachelor of Computer Science and Information Systems

Major: Artificial Intelligence
