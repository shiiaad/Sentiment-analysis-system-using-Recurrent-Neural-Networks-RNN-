# Sentiment Analysis System using Recurrent Neural Networks (RNN)

##  Project Overview

This project implements a **Sentiment Analysis System** using **Recurrent Neural Networks (RNN)** to automatically classify IMDb movie reviews as **Positive** or **Negative**. The model learns sequential relationships between words and captures contextual information from text data to improve sentiment prediction performance.

---

##  Objectives

* Build an automated sentiment classification model.
* Understand sequential dependencies in textual data.
* Train an RNN model on IMDb movie reviews.
* Evaluate performance using standard classification metrics.
* Analyze model effectiveness for binary sentiment prediction.

---

##  Dataset

Dataset Used:

* IMDb Movie Reviews Dataset
* Binary Classification:

  * Positive Reviews
  * Negative Reviews

---

##  Technologies Used

* Python
* NumPy
* Pandas
* TensorFlow
* Keras
* Matplotlib
* Seaborn
* Scikit-learn

---

##  Project Workflow

### 1️ Data Preprocessing

* Text Cleaning
* Tokenization
* Vocabulary Creation
* Sequence Padding
* Train-Test Split

### 2️ Model Development

Implemented an RNN architecture consisting of:

* Embedding Layer
* Simple RNN Layer
* Dense Layers
* Dropout Layer
* Sigmoid Activation

### 3️ Model Training

* Loss Function: Binary Crossentropy
* Optimizer: Adam
* Batch Size Optimization
* Epoch-based Training

### 4️ Model Evaluation

Evaluation Metrics:

* Accuracy Score
* Precision
* Recall
* F1-Score
* Confusion Matrix

---

##  Results

The developed RNN model successfully learns sentiment patterns from movie reviews and achieves competitive classification performance.

Key observations:

* Effective in capturing sequential text dependencies.
* Performs well on binary sentiment classification.
* Suitable for Natural Language Processing applications.

---

##  Visualizations

The project includes:

* Training Accuracy Curve
* Validation Accuracy Curve
* Loss Curve
* Confusion Matrix
* Performance Metrics

---

##  Future Improvements

* Implement LSTM Networks
* Implement GRU Networks
* Hyperparameter Tuning
* Attention Mechanism
* Transformer-based Models
* Model Deployment using Streamlit

---

##  Repository Structure

```bash
├── notebook.ipynb
├── README.md
├── requirements.txt
├── model/
├── images/
└── dataset/
```

---

##  Applications

* Movie Review Analysis
* Customer Feedback Analysis
* Product Review Classification
* Social Media Sentiment Monitoring
* Opinion Mining

---

##  Conclusion

This project demonstrates the application of **Recurrent Neural Networks (RNN)** for sentiment analysis tasks. By leveraging sequential learning capabilities, the model effectively predicts the sentiment polarity of IMDb movie reviews.

---
