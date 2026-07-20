<div align="center">

# Salary Classifier

### Production-Ready Machine Learning Salary Band Classification System

Predict employee salary bands using a Scikit-Learn Pipeline, Flask, and an interactive analytics dashboard.

<br>

![Python](https://img.shields.io/badge/Python-3.12-181717?style=for-the-badge&logo=python)
![Flask](https://img.shields.io/badge/Flask-3.1-181717?style=for-the-badge&logo=flask)
![Scikit Learn](https://img.shields.io/badge/Scikit--Learn-181717?style=for-the-badge&logo=scikitlearn)
![Docker](https://img.shields.io/badge/Docker-181717?style=for-the-badge&logo=docker)
![License](https://img.shields.io/badge/MIT-181717?style=for-the-badge)

</div>

---

# Overview

Salary Classifier is a production-ready Machine Learning application that predicts employee salary bands from demographic and employment information.

Unlike traditional salary prediction projects, this application includes:

- Complete ML Pipeline
- Flask Web Application
- REST API
- Interactive Dashboard
- Docker Deployment
- Probability Predictions
- Feature Importance
- Dataset Analytics
- Modern UI

---

# Architecture

```text
Employee Data
      │
      ▼
Feature Engineering
      │
      ▼
ColumnTransformer
      │
      ├──────────────┐
      ▼              ▼
StandardScaler   OneHotEncoder
      │              │
      └──────┬───────┘
             ▼
 Logistic Regression
             │
             ▼
 Probability Prediction
             │
             ▼
 Flask REST API
             │
             ▼
 Interactive Dashboard
```

---

# Features

## Machine Learning

✔ Logistic Regression

✔ Scikit-Learn Pipeline

✔ ColumnTransformer

✔ StandardScaler

✔ OneHotEncoder

✔ Probability Prediction

✔ Feature Importance

---

## Backend

✔ Flask

✔ REST API

✔ Health Endpoint

✔ Dynamic Statistics

✔ Cached Model Loading

---

## Frontend

✔ Responsive Dashboard

✔ Salary Band Visualization

✔ Prediction History

✔ API Documentation

✔ Interactive Analytics

---

## Deployment

✔ Docker

✔ Gunicorn

✔ uv

---

# Tech Stack

| Category | Technologies |
|-----------|--------------|
| Language | Python |
| Backend | Flask |
| ML | Scikit-Learn |
| Model | Logistic Regression |
| Data | Pandas, NumPy |
| Deployment | Docker, Gunicorn |
| Package Manager | uv |

---

# Folder Structure

```text
salary-classifier/

├── app.py
├── Dockerfile
├── pyproject.toml
│
├── src/
│   ├── train.py
│   └── model.py
│
├── templates/
│   └── index.html
│
├── models/
│   ├── salary_pipeline.pkl
│   └── stats.json
│
└── data/
```

---

# API

## POST `/predict`

Returns

```json
{
  "salary_band": "High",
  "confidence": 0.97,
  "probabilities": {
    "Low": 0.01,
    "Medium": 0.02,
    "High": 0.97
  }
}
```

---

## GET `/stats`

Returns

- Dataset statistics
- Model metrics
- Feature importance
- Salary distribution

---

## GET `/healthz`

Health check endpoint.

---

# Local Setup

```bash
git clone https://github.com/Phinix-Morgan/salary-classifier.git

cd salary-classifier

uv sync

uv run python src/train.py

uv run python app.py
```

---

# Docker

```bash
docker build -t salary-classifier .

docker run -p 5000:5000 salary-classifier
```

---

# Future Improvements

- SHAP Explainability
- Batch Prediction
- CSV Upload
- Authentication
- CI/CD
- Cloud Deployment

---

# License

MIT License

---

<div align="center">

### Built with Flask • Scikit-Learn • Docker • uv

</div>
