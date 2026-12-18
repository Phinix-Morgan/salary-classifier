# Salary Classifier

**Classify an employee profile into a Low, Medium or High salary band using a trained logistic regression model.**

Salary Classifier is a Flask-based machine learning application that accepts demographic and employment features, returns a predicted salary category with per-class probabilities, and provides an interactive dashboard for exploring model performance and compensation patterns in the bundled dataset.

[Getting started](#getting-started) · [API reference](#api-reference) · [Model training](#model-training) · [Deployment](#deployment)

## Overview

Unlike a salary regression model, this system predicts a **category**, not an exact salary amount. The training script derives labels from the original numerical `Salary` field using these intervals:

| Band | Salary range (USD, as represented in the UI) |
| --- | --- |
| Low | 0 < salary ≤ 80,000 |
| Medium | 80,000 < salary ≤ 140,000 |
| High | 140,000 < salary ≤ 200,000 |

Rows outside these intervals or without a valid target are excluded during training.

### Capabilities

- Predict one of three salary bands from six profile features.
- Return class probabilities and maximum predicted probability (confidence).
- Explore compensation distributions, dataset summaries, evaluation metrics and coefficient-based feature importance.
- Keep prediction history in browser local storage.
- Serve a JSON prediction endpoint alongside the interactive web interface.
- Retrain and export the complete preprocessing/classification pipeline.

## Getting started

### Prerequisites

| Requirement | Purpose |
| --- | --- |
| Git | Clone the repository or download the source ZIP. |
| Python 3.12 | Project-pinned Python version; uv can install it. |
| [uv](https://docs.astral.sh/uv/) | Install dependencies from the lockfile and run Python commands. |
| Modern browser | Use the prediction and analytics dashboard. |
| Docker (optional) | Containerized deployment. |

No API key, database, GPU, Node.js, or external inference service is required. Fonts and icons use external CDNs.

### 1. Clone and install

```bash
git clone https://github.com/Phinix-Morgan/salary-classifier.git
cd salary-classifier
uv sync --locked --no-dev
```

If needed, install Python with `uv python install 3.12` before syncing. Run commands from the repository root.

### 2. Run the application

```bash
uv run --no-dev python app.py
```

Open **[http://localhost:5000](http://localhost:5000)**. The supplied `models/salary_pipeline.pkl` is loaded on the first prediction request and cached in the process. Retraining is optional unless the artifact is missing or incompatible.

Press `Ctrl+C` to stop the server.

### 3. Make a prediction

1. Fill in the employee profile in the dashboard or select its randomization option.
2. Select **Predict Salary Band**.
3. Inspect the predicted category, confidence and probability breakdown.
4. Explore the analytics, model performance and prediction history views.

## Input features

Use the exact field names below when calling the API.

| Field | Type | UI options / example |
| --- | --- | --- |
| `Age` | Integer | 18–70 |
| `Department` | String | Engineering, Finance, HR, Marketing, Product, Sales |
| `Job_Title` | String | Analyst, Engineer, Executive, Intern, Manager |
| `Experience_Years` | Integer | 0–40 |
| `Education_Level` | String | Bachelor, Master, PhD |
| `Location` | String | Austin, Chicago, New York, San Francisco, Seattle |

Ranges shown are form constraints, not enforced API bounds. The categorical encoder ignores unfamiliar categories rather than rejecting them.

## API reference

| Method | Route | Purpose |
| --- | --- | --- |
| GET | `/` | Render the interactive dashboard. |
| POST | `/predict` | Return salary classification, confidence and probabilities as JSON. |
| GET | `/stats` | Return committed dataset/model statistics as JSON. |
| GET | `/healthz` | Return service status JSON (`{"status":"ok"}`). |

### POST /predict

The route accepts JSON or form-encoded input. For example, from a POSIX shell:

```bash
curl -X POST http://localhost:5000/predict \
  -H 'Content-Type: application/json' \
  -d '{"Age":32,"Department":"Engineering","Job_Title":"Engineer","Experience_Years":7,"Education_Level":"Bachelor","Location":"New York"}'
```

Illustrative response (values are examples, not a measured prediction for the request above):

```json
{
  "salary_band": "Medium",
  "confidence": 0.82,
  "probabilities": {
    "High": 0.12,
    "Low": 0.06,
    "Medium": 0.82
  }
}
```

Probabilities and confidence are rounded to four decimal places. Confidence is the model's maximum class probability, not a guarantee of correctness.

| HTTP status | Meaning |
| --- | --- |
| 200 | Prediction returned successfully. |
| 400 | One or more required fields missing, or age/experience cannot be converted to integers. |
| 503 | The model artifact is missing; run the training script. |

`/healthz` checks that the web application responds; it does not verify model readiness. `/stats` serves statistics loaded at application startup, so restart after updating artifacts.

## Architecture

```mermaid
flowchart TD
    A[Employee CSV] --> B[Derive three salary bands]
    B --> C[Train / validation / test split]
    C --> D[ColumnTransformer]
    D --> E[StandardScaler: numeric]
    D --> F[OneHotEncoder: categorical]
    E --> G[Logistic regression]
    F --> G
    G --> H[Saved pipeline]
    G --> I[Evaluation and analytics JSON]
    J[Employee profile] --> K[Flask JSON prediction route]
    H --> K
    K --> L[Band and probabilities]
    I --> M[Analytics dashboard]
    L --> M
```

### Technology stack

Python, Flask, Jinja, scikit-learn, pandas, NumPy, joblib, HTML/CSS/JavaScript, uv, Gunicorn and Docker.

## Model training

Train from the bundled [data/Employers_data.csv](data/Employers_data.csv):

```bash
uv run --no-dev python src/train.py
```

The script derives the target labels, selects the six input features, and performs an approximately 70/15/15 train/validation/test split. It fits a `ColumnTransformer` (numerical standardization and categorical one-hot encoding) and multinomial-capable logistic regression (`max_iter=1000`). The validation subset is created but is not used for tuning or evaluation in the current script.

The script updates:

- `models/salary_pipeline.pkl` — preprocessing and fitted classifier saved together using joblib.
- `models/stats.json` — dataset insights, salary distribution, held-out test metrics and normalized coefficient magnitudes.

Restart the application after training to reload the cached model and statistics.

### Recorded evaluation

The following values are from the committed [models/stats.json](models/stats.json), not independently reproduced benchmarks.

| Metric | Result |
| --- | ---: |
| Eligible employee records | 9,827 |
| Held-out test records | 1,475 |
| Test accuracy | 0.960 |
| Weighted F1 | 0.960 |
| Macro ROC-AUC (one-vs-rest) | 0.996 |

Coefficient-based importance is aggregated by raw feature and normalized; it expresses relative model weight magnitude, not causality or individual explanations.

## Deployment

### Docker

```bash
docker build -t salary-classifier .
docker run --rm -p 127.0.0.1:5000:5000 salary-classifier
```

Open [http://localhost:5000](http://localhost:5000). The Docker image uses Python 3.12, locked dependencies and Gunicorn with four workers. It includes the committed model and statistics. No training is performed at build time.

### Gunicorn without Docker (Linux/macOS)

```bash
uv run --no-dev gunicorn --workers 4 --bind 127.0.0.1:5000 app:app
```

The Flask launcher and Docker command read `PORT` (default 5000). Changing the container port also requires updating the port mapping.

## Repository structure

```text
salary-classifier/
├── app.py                     # Flask dashboard and API routes
├── src/
│   ├── train.py               # Data preparation, training and evaluation
│   └── model.py               # Cached pipeline loader and prediction
├── data/Employers_data.csv    # Training dataset
├── models/
│   ├── salary_pipeline.pkl    # Fitted preprocessing/classification pipeline
│   └── stats.json             # Evaluation and dataset analytics
├── templates/index.html       # Interactive dashboard
├── Dockerfile
├── pyproject.toml
└── uv.lock
```

## Troubleshooting

| Symptom | Resolution |
| --- | --- |
| Prediction returns 503 | Restore the model or run the training command from the repository root and restart. |
| Prediction returns 400 | Check all six required field names and integer values. |
| Metrics are stale after training | Restart the server to reload statistics and model. |
| Dependency or artifact loading error | Use Python 3.12 with the committed lockfile; retrain if the artifact is incompatible. |

## Responsible use and limitations

This is an ML demonstration for exploring the bundled dataset, not a compensation decision system. Performance outside the dataset, fairness across demographic groups and model calibration have not been independently established. Age and other profile attributes may encode bias; do not use this model to determine real compensation, hiring or eligibility.

The API does not implement authentication, rate limiting, full schema/range validation or fairness monitoring. The dashboard saves prediction history locally in the browser; avoid using sensitive employee information. No automated test suite is present. Load only trusted serialized model files.

## License

The previous project documentation declared MIT; no standalone license file is present in this repository.
