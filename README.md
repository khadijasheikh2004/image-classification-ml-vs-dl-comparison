# Image Classification: ML vs Deep Learning Comparison 

## Overview
This project compares multiple machine learning and deep learning techniques for binary image classification using a cats vs dogs dataset.

It evaluates classical ML models (KNN, SVM), a custom CNN, and a transfer learning model (MobileNetV2) based on accuracy, training time, and memory usage.

---

## Problem Statement
The goal is to classify images into two categories (cats and dogs) using different machine learning approaches and compare their performance.

---

## Why I Built This
I built this project to:
- Compare classical ML algorithms with deep learning methods
- Understand performance trade-offs (accuracy, speed, memory)
- Apply transfer learning using pre-trained models
- Work with real-world image datasets

---

## Dataset
- Source: Kaggle Cats vs Dogs Dataset  
- Link: https://www.kaggle.com/datasets/dinesh873/dog-vs-cat-data  

Dataset contains labeled images of cats and dogs.

---

## Methodology

### 1. Data Preprocessing
- Resize images to 128×128
- Normalize pixel values
- Convert images into arrays

### 2. Train-Test Split
- 80% training data
- 20% testing data

---

## Models Implemented

### K-Nearest Neighbors (KNN)
- Flattened image input
- k = 5

### Support Vector Machine (SVM)
- Linear kernel
- Works on flattened pixel features

### Deep Learning (CNN)
- Custom Convolutional Neural Network
- Multiple convolution + pooling layers
- Fully connected dense layers

### Transfer Learning
- MobileNetV2 (pre-trained on ImageNet)
- Frozen base layers
- Custom classification head

---

## Evaluation Metrics
- Accuracy (%)
- Training Time (seconds)
- Memory Usage (KB)

---

## How to Run

1. Install dependencies:
pip install -r requirements.txt

2. Add your Kaggle API key:
- Place kaggle.json in ~/.kaggle/

3. Download dataset:
kaggle datasets download -d dinesh873/dog-vs-cat-data

4. Extract dataset:
unzip dog-vs-cat-data.zip

5. Run the notebook:
jupyter notebook

Open and run:
image_classification.ipynb

---

## Output
- Accuracy comparison of all models
- Training time comparison
- Memory usage comparison
- Final results table showing performance of each algorithm

---

## Conclusion
- Classical ML models (KNN, SVM) are faster but less accurate on image data
- CNN performs better by learning spatial features
- Transfer Learning (MobileNetV2) achieves the best performance due to pre-trained feature extraction
