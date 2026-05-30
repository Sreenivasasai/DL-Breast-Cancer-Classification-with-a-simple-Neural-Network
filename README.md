
# Breast Cancer Classification using a Simple Neural Network (Deep Learning)

## Project Overview

This project demonstrates how to build a simple Artificial Neural Network (ANN) using TensorFlow and Keras to classify breast cancer tumors as **Benign** or **Malignant**. The model is trained on the Breast Cancer Wisconsin Dataset available in Scikit-learn.

The project covers the complete machine learning workflow including data preprocessing, feature scaling, model building, training, evaluation, and prediction.

---

## Dataset

The dataset is loaded using Scikit-learn's built-in Breast Cancer dataset.

* Total Features: 30
* Target Classes:

  * 0 → Malignant
  * 1 → Benign
* Total Samples: 569

---

## Technologies Used

* Python
* NumPy
* Pandas
* Matplotlib
* Scikit-learn
* TensorFlow
* Keras

---

## Project Workflow

### 1. Import Required Libraries

* NumPy
* Pandas
* Matplotlib
* Scikit-learn
* TensorFlow/Keras

### 2. Load Dataset

The Breast Cancer dataset is loaded from Scikit-learn and converted into a Pandas DataFrame.

### 3. Data Preprocessing

* Check dataset shape
* View dataset information
* Check missing values
* Perform statistical analysis
* Analyze class distribution

### 4. Feature and Target Separation

* Features (X)
* Labels (Y)

### 5. Train-Test Split

Dataset is divided into:

* 80% Training Data
* 20% Testing Data

### 6. Feature Scaling

StandardScaler is used to standardize the feature values.

### 7. Neural Network Architecture

Input Layer:

* 30 Features

Hidden Layer:

* Dense Layer with 20 neurons
* ReLU Activation

Output Layer:

* Dense Layer with 2 neurons
* Sigmoid Activation

### 8. Model Compilation

* Optimizer: Adam
* Loss Function: Sparse Categorical Crossentropy
* Metric: Accuracy

### 9. Model Training

The model is trained for 10 epochs with validation data.

### 10. Model Evaluation

Model performance is evaluated using the test dataset.

### 11. Prediction System

A predictive system is created to classify new patient data as:

* Benign
* Malignant

---

## Results

The trained Neural Network achieves high classification accuracy on the Breast Cancer dataset and effectively predicts tumor categories.

---

## Visualizations

The project includes:

* Training Accuracy vs Validation Accuracy
* Training Loss vs Validation Loss

These graphs help analyze model performance during training.

---

## Key Learning Outcomes

* Data preprocessing and normalization
* Neural Network implementation using Keras
* Model training and evaluation
* Classification problems in Deep Learning
* Building real-world healthcare prediction systems

---

## Future Improvements

* Hyperparameter tuning
* Cross-validation
* Additional hidden layers
* Dropout regularization
* Comparison with other Machine Learning algorithms


