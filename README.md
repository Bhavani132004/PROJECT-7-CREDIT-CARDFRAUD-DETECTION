# Credit Card Fraud Detection using Machine Learning

## Project Overview

This project aims to detect fraudulent credit card transactions using Machine Learning techniques.

Credit card fraud detection is a highly imbalanced classification problem where fraudulent transactions represent only a very small percentage of the total transactions. The project uses data preprocessing, sampling techniques, and Logistic Regression to classify transactions as legitimate or fraudulent.

---

## Features

- Exploratory Data Analysis (EDA)
- Handling Imbalanced Dataset
- Data Sampling
- Feature Selection
- Train-Test Split
- Logistic Regression Model
- Accuracy Evaluation
- Fraud Detection Prediction System

---

## Dataset Information

The dataset contains anonymized credit card transactions.

### Features

| Feature | Description |
|---------|-------------|
| Time | Seconds elapsed between transactions |
| V1-V28 | PCA transformed features |
| Amount | Transaction Amount |
| Class | Target Variable |

### Target Variable

- **0 → Legitimate Transaction**
- **1 → Fraudulent Transaction**

---

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn

---

## Machine Learning Algorithm

### Logistic Regression

Logistic Regression is used because:

- It performs well for binary classification problems.
- Easy to interpret.
- Computationally efficient.
- Suitable for fraud detection baseline models.

---

## Project Workflow

### Step 1: Import Libraries

Import required libraries for data processing and machine learning.

### Step 2: Load Dataset

Read the credit card transactions dataset.

### Step 3: Explore Dataset

Analyze:

- Dataset Shape
- Missing Values
- Statistical Summary
- Class Distribution

### Step 4: Handle Imbalanced Data

Fraud transactions are significantly fewer than legitimate transactions.

Techniques used:

- Random Sampling
- Undersampling

### Step 5: Split Features and Labels

Features:

```
V1-V28
Amount
Time
```

Target:

```
Class
```

---

### Step 6: Train-Test Split

Typical split:

- 80% Training
- 20% Testing

```python
train_test_split(
X,
Y,
test_size=0.2,
stratify=Y,
random_state=2
)
```

---

### Step 7: Train Logistic Regression Model

```python
model = LogisticRegression()

model.fit(X_train,Y_train)
```

---

### Step 8: Evaluate Performance

Metrics used:

- Accuracy Score
- Precision
- Recall
- F1 Score
- Confusion Matrix


Example:

```python
accuracy_score(Y_test,prediction)
```

---

### Step 9: Fraud Prediction

Input transaction details.

Model predicts:

```text
0 → Legitimate Transaction

1 → Fraudulent Transaction
```

---

## Installation

Install dependencies:

```bash
pip install pandas
pip install numpy
pip install scikit-learn
pip install matplotlib
pip install seaborn
```

Or

```bash
pip install pandas numpy scikit-learn matplotlib seaborn
```

---

## Running the Project

Start Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```bash
credit_card_detection.ipynb
```

Run all cells.

---

## Model Performance

Typical Results:

Training Accuracy:

```text
95% – 99%
```

Testing Accuracy:

```text
90% – 99%
```

> Accuracy may vary depending on the sampling technique and train-test split.

---

## Challenges

Credit card fraud detection datasets are highly imbalanced.

Example:

```text
Legitimate Transactions : 284315

Fraud Transactions : 492
```

This imbalance can bias models toward predicting only legitimate transactions.

---

## Future Improvements

Implement:

- SMOTE Oversampling
- Random Forest
- XGBoost
- LightGBM
- Isolation Forest
- Deep Learning Models
- Autoencoders
- Real-time Fraud Detection API
- Streamlit Web Application
- Flask Deployment

---

## Sample Prediction

Input:

```python
input_data=(...)
```

Prediction:

```text
Fraudulent Transaction
```

or

```text
Legitimate Transaction
```

---

## Evaluation Metrics

### Accuracy

Measures overall correctness.

### Precision

Measures fraud prediction reliability.

### Recall

Measures ability to detect frauds.

### F1 Score

Balance between precision and recall.

### Confusion Matrix

Visualizes prediction results.

---

## Applications

- Banking Systems
- Online Payment Gateways
- E-commerce Platforms
- Financial Institutions
- Cybersecurity Solutions

---
