# Customer Churn Prediction Model

## Overview

Customer churn prediction is an important machine learning application that helps businesses identify customers who are likely to discontinue using a service. This project implements a customer churn prediction system using an Artificial Neural Network (ANN) built with TensorFlow and provides an interactive web interface using Streamlit.

The application allows users to enter customer information and predicts the probability of customer churn in real time.

---

## Features

* Predicts whether a customer is likely to leave the bank.
* Interactive web application built with Streamlit.
* Artificial Neural Network (ANN) implemented using TensorFlow/Keras.
* Data preprocessing using Scikit-learn.
* Automatic feature scaling before prediction.
* Real-time churn probability estimation.

---

## Tech Stack

* Python
* TensorFlow / Keras
* Scikit-learn
* Streamlit
* Pandas
* NumPy
* Pickle

---

## Project Structure

```text
Customer-Churn-Prediction-Model/
│
├── app.py                 # Streamlit application
├── ANN.ipynb              # Model training and experimentation
├── churn_model.h5         # Trained ANN model
├── scaler.pkl             # Saved feature scaler
├── churn_Modelling.csv    # Dataset
├── requirements.txt       # Project dependencies
└── .gitignore
```

---

## Installation

### Clone the repository

```bash
git clone https://github.com/<your-username>/Customer-Churn-Prediction-Model.git
cd Customer-Churn-Prediction-Model
```

### Create a virtual environment

```bash
python -m venv venv
```

### Activate the virtual environment

**Windows**

```bash
venv\Scripts\activate
```

**Linux / macOS**

```bash
source venv/bin/activate
```

### Install dependencies

```bash
pip install -r requirements.txt
```

---

## Run the Application

Start the Streamlit application:

```bash
streamlit run app.py
```

After the application starts, open:

```
http://localhost:8501
```

---

## Model Workflow

1. Load the trained ANN model.
2. Load the saved feature scaler.
3. Collect customer information from the user.
4. Encode categorical features.
5. Scale numerical features.
6. Predict customer churn probability.
7. Display the prediction result through the Streamlit interface.

---

## Input Features

The model uses the following customer attributes:

* Credit Score
* Geography
* Gender
* Age
* Tenure
* Account Balance
* Number of Products
* Credit Card Ownership
* Active Member Status
* Estimated Salary

---

## Output

The application predicts:

* **High Churn Risk** – Customer is likely to leave the bank.
* **Low Churn Risk** – Customer is likely to remain with the bank.

---

## Future Improvements

* Improve prediction accuracy through hyperparameter tuning.
* Compare ANN with traditional machine learning algorithms.
* Add model explainability using SHAP or LIME.
* Deploy the application on a cloud platform.

---

