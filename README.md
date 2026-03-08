# 🛡️ FraudShield AI

FraudShield-AI is a Machine Learning web application that detects **fraudulent credit card transactions** using a trained **Random Forest classifier**. The application allows users to input transaction features and instantly determine whether a transaction is **legitimate or fraudulent**, along with a **fraud risk probability score**.

---

##  Features

* Credit card fraud detection using Machine Learning
* Random Forest classification model
* Real-time transaction analysis
* Fraud probability risk score
* Flask web interface
* REST API endpoint for predictions
* Clean project architecture for ML deployment

---

##  Tech Stack

* **Python** – Core programming language
* **Pandas** – Data processing and analysis
* **NumPy** – Numerical computations
* **Scikit-learn** – Machine learning model training
* **Flask** – Web application backend
* **HTML/CSS** – Frontend user interface
* **Joblib** – Model serialization

---

##  Dataset

The model is trained using the **Credit Card Fraud Detection Dataset**.

Dataset source:

[https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)

Dataset characteristics:

* 284,807 transactions
* 492 fraudulent transactions
* Highly imbalanced dataset
* 30 anonymized transaction features
* Features transformed using PCA for privacy

**Note:** The dataset is not included in this repository due to GitHub file size limits.

---

##  Project Structure

```
FraudShield-AI
│
├── src
│   ├── train_model.py
│   ├── predict.py
│   └── preprocess.py
│
├── templates
│   └── index.html
│
├── static
│   └── style.css
│
├── models
│   └── saved machine learning models
│
├── data
│   └── dataset (not included in repo)
│
├── app.py
├── requirements.txt
└── README.md
```

---

##  Installation

### 1️ Clone the repository

```bash
git clone https://github.com/snapradeon2005123/FraudShield-AI.git
```

### 2️ Navigate to the project directory

```bash
cd FraudShield-AI
```

### 3️ Install dependencies

```bash
pip install -r requirements.txt
```

---

##  Download Dataset

Download the dataset from Kaggle:

[https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)

Place the dataset file in the following folder:

```
data/creditcard.csv
```

---

##  Train the Model

Run the training script:

```bash
python src/train_model.py
```

This step will:

* Train the Random Forest model
* Evaluate model performance
* Save the trained model and scaler

Generated files:

```
models/fraud_model.pkl
models/scaler.pkl
```

---

##  Run the Web Application

Start the Flask server:

```bash
python app.py
```

Open the application in your browser:

```
http://127.0.0.1:5000
```

You can now enter **transaction feature values** to analyze fraud risk.

---

##  API Endpoint

The application also provides a REST API for predictions.

### Endpoint

```
POST /api/predict
```

### Example Request

```json
{
  "features": [0.1, -1.2, 0.3, 0.5, ...]
}
```

### Example Response

```json
{
  "prediction": "Fraudulent Transaction | Risk Score: 92%"
}
```

---

##  Machine Learning Model

**Algorithm Used:** Random Forest Classifier

Reasons for using Random Forest:

* Handles imbalanced datasets effectively
* Robust against overfitting
* Works well with tabular financial data

---

##  Future Improvements

Potential upgrades for the project:

* Fraud analytics dashboard
* Transaction visualization charts
* Model performance monitoring
* Deployment to cloud platforms
* FastAPI microservice version

---

##  Author

**Mohith**
Computer Science Engineering Student

GitHub:

[https://github.com/snapradeon2005123](https://github.com/snapradeon2005123)

---

##  Support

If you found this project useful, consider **starring the repository** to support the project.
