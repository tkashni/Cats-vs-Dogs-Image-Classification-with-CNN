# Cats vs Dogs Image Classification using CNN | Deep Learning Project with Python & TensorFlow
A Convolutional Neural Network (CNN) model for binary image classification that distinguishes between cats and dogs using the TensorFlow/Keras framework.
A deep learning project that implements a Convolutional Neural Network (CNN) for binary image classification to distinguish between cats and dogs.

## 📋 Project Overview

This project demonstrates how to build, train, and evaluate a CNN model for image classification using TensorFlow and Keras. The model is trained on the popular Cats and Dogs dataset to classify images into two categories: cats and dogs.

## 🚀 Features

- **Data Augmentation**: Implements extensive image augmentation to improve model generalization
- **CNN Architecture**: Custom CNN with multiple convolutional and pooling layers
- **Early Stopping**: Prevents overfitting with callback mechanisms
- **Model Checkpointing**: Saves the best model during training
- **Performance Visualization**: Training history plots for accuracy and loss

## 📊 Dataset

The dataset used is the **Cats and Dogs Filtered Dataset** from Google:
- **Training set**: 2,000 images (1,000 cats, 1,000 dogs)
- **Validation set**: 1,000 images (500 cats, 500 dogs)

**Download link**: https://storage.googleapis.com/mledu-datasets/cats_and_dogs_filtered.zip

## 🏗️ Model Architecture

The CNN model consists of:
- 4 Convolutional layers with ReLU activation
- 4 MaxPooling layers for dimensionality reduction
- Dropout layer (0.5) for regularization
- Fully connected dense layers
- Sigmoid output layer for binary classification
