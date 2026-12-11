# Transaction Anomaly Detector

[![Python](https://img.shields.io/badge/Python-3.11%2B-blue.svg?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.104%2B-009688.svg?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Scikit-Learn](https://img.shields.io/badge/scikit--learn-1.3%2B-F7931E.svg?style=for-the-badge&logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![Build Status](https://img.shields.io/badge/CI-passing-brightgreen.svg?style=for-the-badge&logo=github-actions&logoColor=white)](#automated-testing)
[![Code Style: Black](https://img.shields.io/badge/code%20style-black-000000.svg?style=for-the-badge)](https://github.com/psf/black)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)

A production-grade machine learning service designed for real-time fraud scoring and anomaly detection across high-velocity financial transaction streams. By combining unsupervised anomaly detection (**Isolation Forest**) with supervised classification (**Random Forest**), the system provides robust risk scoring, localized anomaly attribution, and automated model lifecycle management.

---

## 🎯 Problem Statement & Target Audience

### Problem Statement
E-commerce platforms, payment gateways, and banking institutions face persistent revenue leakage and immense operational overhead due to fraudulent transactions. Legacy rule-based detection engines suffer from significant flaws:
* **High False-Positive Rates**: Rigid thresholds block legitimate customer transactions, degrading user experience and conversion rates.
* **Inability to Adapt**: Static rules fail against emerging threat vectors, coordinated fraud rings, and novel velocity patterns.
* **Lack of Auditability**: Black-box flags leave risk operations and compliance teams without actionable explanations for why a transaction was flagged.

### Target Audience
* **Risk & Fraud Operations Teams**: Require interpretable, real-time risk scores with localized feature attributions for rapid dispute auditing.
* **MLOps & Backend Engineers**: Need a container-ready microservice with sub-100ms inference latency, rigorous schema validation, and CLI-driven training workflows.
* **Financial Infrastructure Platforms**: Looking for continuous fraud monitoring capable of processing low-latency batch and stream transaction payloads.

---

## ✨ Key Features

* **Real-Time Dual-Model Scoring Endpoint**: High-throughput FastAPI HTTP REST endpoints backed by Scikit-Learn's `Isolation Forest` (unsupervised outlier detection) and `Random Forest` (supervised classification) to deliver weighted risk scores.
* **Dynamic Feature Engineering Pipeline**: Automated feature extraction computing rolling velocity metrics (e.g., transaction count per time window), spend deviations from historical baselines, and weighted categorical risk scores.
* **Model Explainability & Attribution Layer**: Localized feature importance extraction providing exact percentage contributions and threshold triggers for every flagged anomaly, ensuring audit transparency.
* **Automated Model Lifecycle CLI**: Command-line interface utilizing `Joblib` for model training, offline performance evaluation, artifact versioning, and seamless serialization for production deployments.

---

## 🏗️ Architecture & System Design

The system processes incoming raw transaction events through a pipeline that cleanses, enriches, scores, and attributes risk before emitting structured HTTP responses.

```
                  +-----------------------------+
                  | Raw Transaction Request Payload|
                  +--------------+--------------+
                                 |
                                 v
                  +-----------------------------+
                  |  Pydantic Schema Validation |
                  |       (src/models.py)       |
                  +--------------+--------------+
                                 |
                                 v
                  +-----------------------------+
                  | Feature Engineering Pipeline|
                  | Velocity metrics & spend dev |
                  |        (src/core.py)        |
                  +--------------+--------------+
                                 |
                 +---------------+---------------+
                 |                               |
                 v                               v
    +-------------------------+     +-------------------------+
    |    Isolation Forest     |     |      Random Forest      |
    |  Unsupervised Anomaly   |     | Supervised Risk Scoring |
    +------------+------------+     +------------+------------+
                 |                               |
                 +---------------+---------------+
                                 |
                                 v
                  +-----------------------------+
                  | Ensemble Aggregator & Engine|
                  | Localized Feature Attribution|
                  |        (src/core.py)        |
                  +--------------+--------------+
                                 |
                                 v
                  +-----------------------------+
                  | FastAPI REST Service Output |
                  |       (src/api.py)          |
                  +-----------------------------+
```

### Module Breakdown

| Module | Purpose |
| :--- | :--- |
| `src/models.py` | Pydantic domain schemas for transaction payloads, engineered features, risk score responses, local explanations, and model artifact metadata. |
| `src/core.py` | Feature engineering pipeline, dual-model risk scoring engine (Isolation Forest + Random Forest), model explainability attributions, and artifact serialization lifecycle. |
| `src/api.py` | FastAPI HTTP routes for single/batch real-time risk scoring, localized anomaly explanations, model status check, and API error handlers. |
| `src/main.py` | CLI interface for model training, evaluation, artifact export, and Uvicorn server startup script. |

---

## 💻 Technology Stack

* **Core Language**: Python 3.11+
* **ML Framework**: Scikit-Learn 1.3+
* **API Service**: FastAPI, Uvicorn
* **Data Processing**: Pandas, NumPy
* **Serialization & State**: Joblib
* **Data Validation**: Pydantic v2
* **Visualization & Analytics**: Matplotlib
* **Test Automation**: pytest, HTTPX

---

## 🚀 Installation & Virtual Environment Setup

### Prerequisites
* Python 3.11 or higher installed on your system.
* `pip` and `virtualenv` utilities.

### Setup Instructions

1. **Clone the repository**:
   ```bash
   git clone https://github.com/your-org/transaction-anomaly-detector.git
   cd transaction-anomaly-detector
   ```

2. **Create and activate a virtual environment**:
   * **Linux/macOS**:
     ```bash
     python3 -m venv venv
     source venv/bin/venv/activate
     ```
   * **Windows**:
     ```cmd
     python -m venv venv
     venv\Scripts\activate
     ```

3. **Install dependencies**:
   ```bash
   pip install --upgrade pip
   pip install -r requirements.txt
   ```

---

## ⚙️ Environment Variables Configuration

Copy `.env.example` to `.env` to configure localized environment settings:

```bash
cp .env.example .env
```

### Supported Configuration Keys

```ini
# Application Configuration
APP_NAME="Transaction Anomaly Detector"
APP_ENV="development"
LOG_LEVEL="INFO"
HOST="0.0.0.0"
PORT=8000

# Model Paths & Lifecycle Settings
MODEL_ARTIFACT_PATH="artifacts/anomaly_detector_v1.joblib"
ISOLATION_FOREST_CONTAMINATION=0.02
RANDOM_FOREST_TREES=100
MIN_RISK_THRESHOLD=0.65

# Feature Pipeline Thresholds
VELOCITY_WINDOW_MINUTES=60
SPEND_DEVIATION_ZSCORE=2.5
```

---

## 🧰 Usage Guide

### 1. Command-Line Interface (CLI)

The application provides a unified CLI via `src/main.py` for model lifecycle management and service execution.

#### Train Model Artifacts
Train both Isolation Forest and Random Forest models on sample/historical data and export serialized artifacts:
```bash
python -m src.main train --data-path data/transactions.csv --output-dir artifacts/
```

#### Evaluate Model Metrics
Run offline evaluation metrics (Precision, Recall, ROC-AUC, Anomaly Yield) on a dataset:
```bash
python -m src.main evaluate --data-path data/test_transactions.csv --model-path artifacts/anomaly_detector_v1.joblib
```

#### Start FastAPI Web Server
Run the production web server serving inference endpoints:
```bash
python -m src.main serve --host 0.0.0.0 --port 8000 --reload
```

---

### 2. API Endpoints & Request/Response Examples

Once the server is running (`http://localhost:8000`), access interactive docs at `http://localhost:8000/docs`.

#### Health & Model Status
`GET /health`

```bash
curl -X GET "http://localhost:8000/health" -H "accept: application/json"
```

**Response (`200 OK`)**:
```json
{
  "status": "healthy",
  "model_loaded": true,
  "model_version": "v1.2.0",
  "timestamp": "2023-10-27T10:15:30Z"
}
```

---

#### Score Single Transaction
`POST /score`

```bash
curl -X POST "http://localhost:8000/score" \
  -H "Content-Type: application/json" \
  -d '{
    "transaction_id": "tx_9876543210",
    "user_id": "usr_102938",
    "amount": 4850.00,
    "currency": "USD",
    "timestamp": "2023-10-27T10:14:00Z",
    "merchant_category": "electronics",
    "device_id": "dev_mac_9921",
    "location": "US-CA"
  }'
```

**Response (`200 OK`)**:
```json
{
  "transaction_id": "tx_9876543210",
  "risk_score": 0.87,
  "is_anomaly": true,
  "decision": "FLAG_FOR_REVIEW",
  "model_version": "v1.2.0",
  "scores": {
    "isolation_forest_anomaly_score": -0.42,
    "random_forest_probability": 0.89
  }
}
```

---

#### Localized Anomaly Explanation
`POST /explain`

```bash
curl -X POST "http://localhost:8000/explain" \
  -H "Content-Type: application/json" \
  -d '{
    "transaction_id": "tx_9876543210",
    "user_id": "usr_102938",
    "amount": 4850.00,
    "currency": "USD",
    "timestamp": "2023-10-27T10:14:00Z",
    "merchant_category": "electronics",
    "device_id": "dev_mac_9921",
    "location": "US-CA"
  }'
```

**Response (`200 OK`)**:
```json
{
  "transaction_id": "tx_9876543210",
  "overall_risk_score": 0.87,
  "primary_triggers": [
    "HIGH_SPEND_DEVIATION",
    "VELOCITY_SPIKE"
  ],
  "feature_attributions": [
    {
      "feature_name": "amount_z_score",
      "value": 3.85,
      "contribution_percentage": 48.2
    },
    {
      "feature_name": "velocity_1h_count",
      "value": 14.0,
      "contribution_percentage": 31.5
    },
    {
      "feature_name": "merchant_risk_score",
      "value": 0.75,
      "contribution_percentage": 20.3
    }
  ]
}
```

---

## 🧪 Automated Testing

The repository contains test suites verifying model inference precision, dynamic feature engine outputs, and API HTTP error handling.

Execute full test suite using `pytest`:

```bash
# Run all unit and API endpoint tests
pytest

# Run tests with verbose output and coverage report
pytest -v --cov=src tests/
```

---

## 📂 Project Structure

```
transaction-anomaly-detector/
├── .env.example              # Environment variables template file
├── .gitignore                # Git exclusion rules
├── requirements.txt          # Python runtime dependencies
├── src/                      # Application source code
│   ├── __init__.py           # Package marker
│   ├── api.py                # FastAPI routing and request handlers
│   ├── core.py               # Feature processing and ML inference engine
│   ├── main.py               # CLI entry point and web server startup script
│   └── models.py             # Pydantic domain and schema definitions
└── tests/                    # Automated test suite
    ├── __init__.py           # Test package marker
    ├── test_api.py           # Integration tests for FastAPI endpoints
    └── test_core.py          # Unit tests for core engine & features
```

---

## 🛣️ Roadmap & Future Enhancements

- [ ] **Streaming Pipeline Integration**: Add native Kafka and Redis consumers for sub-20ms real-time stream processing.
- [ ] **SHAP/LIME Integration**: Replace heuristic local attribution with exact TreeSHAP values for enhanced auditor transparency.
- [ ] **Automated Retraining Loop**: Implement automated drift detection using Kolmogorov-Smirnov tests to trigger online model updates.
- [ ] **Graph Neural Network Engine**: Incorporate link analysis to identify complex multi-entity fraud rings and collusion.

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.