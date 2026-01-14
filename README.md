## Run Locally

## Run Locally

```bash

🧠 Intelligent Customer Churn & Complaint Insight Engine
Enterprise Edition — A Cognitive AI SaaS Platform

A multi-layered explainable AI system that predicts customer churn, explains why customers leave, and cognitively analyzes customer complaints using deep learning and NLP.

📖 Table of Contents

Project Overview

Business Impact

System Architecture

SRS Compliance & Implementation

Technology Stack

Installation & Setup

Running the System

API Documentation

Dashboard Usage

Enterprise Upgrades

Future Roadmap

Credits

🔭 Project Overview

The Churn Intelligence Engine is not a simple ML model — it is a Cognitive Decision Support System.

Most churn tools only answer “Who will leave?”
This platform answers:

Who is at risk? – Predictive AI

Why are they leaving? – SHAP Explainability

How severe is their frustration? – NLP Severity Engine

What is the root cause? – Keyword & intent extraction

It transforms raw data into human-readable business intelligence.

💼 Business Impact
Problem	Our Solution
Unknown churn drivers	SHAP root-cause intelligence
Reactive customer support	Predictive churn prevention
Angry customers escalation	NLP-based severity classifier
Manual analysis	Automated decision intelligence
🌟 Unique Selling Points

Dual-Brain Architecture – Structured + Unstructured AI

Explainable AI (XAI) – Transparent model decisions

Enterprise Security – API-Key protected SaaS API

Self-Correcting Loop – False-positive learning engine

Human-Friendly Dashboard – Streamlit UI for managers

🏗 System Architecture
graph TD
    User --> UI[Streamlit Dashboard]
    UI -->|X-API-Key| API[FastAPI Server]

    subgraph "Intelligence Core"
        API --> Pre[Preprocessor]
        Pre --> Model[Neural Net / XGBoost]
        Model --> SHAP[Explainability Engine]

        API --> NLP[Advanced NLP Engine]
        NLP --> Insight[Insight Generator]
    end

    SHAP --> UI
    Insight --> UI

✅ SRS Compliance & Implementation
ID	Requirement	Status	Implementation
FR1	Churn Prediction	✅	Neural Network Champion
FR2	Complaint Severity	✅	TF-IDF + Logistic NLP
FR3	Root Cause Detection	✅	Keyword extraction
FR4	Business Insights	✅	Visual dashboard
FR5	SHAP Explainability	✅	API integrated
FR6	SaaS Deployment	✅	FastAPI backend
Ent-1	Interaction Features	✅	Tenure × MonthlyCharges
Ent-2	Deep Learning Model	✅	Keras NN
Ent-3	Security Layer	✅	API Key Authentication
🛠 Technology Stack

ML & NLP
Scikit-Learn, XGBoost, TensorFlow/Keras, SMOTE, TextBlob, NLTK

Explainability
SHAP

Backend
FastAPI, Uvicorn, Pydantic

Frontend
Streamlit, Plotly

Data
Pandas, NumPy, Joblib

⚙️ Installation & Setup
git clone https://github.com/yourusername/churn-intelligence-engine.git
cd churn-intelligence-engine

python -m venv venv
venv\Scripts\activate

pip install -r requirements.txt
python -m textblob.download_corpora


Place dataset in:

data/raw/WA_Fn-UseC_-Telco-Customer-Churn.csv

🚀 Running the System
Terminal 1 – Backend
python src/main.py


Runs on: http://127.0.0.1:8000

Terminal 2 – Dashboard
streamlit run src/dashboard.py


Runs on: http://localhost:8501

📡 API Documentation
Endpoint	Purpose
GET /	Health Check
POST /predict_churn	Churn Prediction + SHAP
POST /analyze_complaint	NLP Severity

Security:
X-API-Key: sk-proj-churn-secure-2026-v1

🖥 Dashboard Usage

Live Prediction Panel

Bulk CSV Analyzer

Complaint Decoder (Severity Meter)


========running short========
pip install -r requirements.txt
python src/main.py
streamlit run src/dashboard.py



🏆 Enterprise Upgrades

Neural Network Champion (ROC-AUC > 0.826)

Interaction Feature Engineering

Automated Error-Learning Loop

API-Key Security Layer

SHAP Global + Local Explainability

🔮 Future Roadmap

Docker & Kubernetes deployment

PostgreSQL CRM integration

LLM Auto-response Engine

Real-time churn monitoring

👨‍💻 Credits

Founder: AJ