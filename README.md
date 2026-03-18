# 🧬 Automated Drug Candidate Evaluation Platform (ADCEP)

![Python](https://img.shields.io/badge/Python-3.11-blue?style=for-the-badge&logo=python)
![Plotly Dash](https://img.shields.io/badge/Dash-Plotly-0081CB?style=for-the-badge&logo=plotly)
![Scikit-Learn](https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=for-the-badge&logo=scikit-learn&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)

> **Disclaimer:** This repository serves as a **public architectural overview and portfolio demonstration**. The source code logic in `.py` files has been intentionally obfuscated to protect proprietary intellectual property.

## 🚀 Overview

**ADCEP** is a comprehensive, scalable Python-based platform designed for the automated evaluation of chemical compounds. It streamlines the complex process of drug candidate discovery by evaluating compounds for **drug-likeness** and predicting **ADMET** (Absorption, Distribution, Metabolism, Excretion, and Toxicity) properties.

The platform orchestrates everything from data ingestion from public chemical databases to machine learning model training and interactive visualizations.

## 🌟 Key Features

*   **⚡ Automated Data Acquisition:** Seamless integration with major chemical databases like ChEMBL and PubChem to fetch compound data.
*   **💾 Robust Data Storage:** Designed around a PostgreSQL backend with RDKit cartridge support for advanced cheminformatics querying.
*   **🧪 Chemical Processing & Standardization:** Automated cleaning, standardizing, and feature calculation (e.g., molecular descriptors, fingerprints) using RDKit.
*   **🧠 Machine Learning Pipeline:** Built-in framework for training predictive models (Random Forest, XGBoost) to predict ADMET properties with MLflow designed for experiment tracking.
*   **📊 Interactive Web Interface:** A Plotly Dash frontend allowing users to input SMILES strings, visualize chemical structures, and instantly view predicted properties.

## 🏗️ System Architecture

```mermaid
graph TD
    A[Data Sources ChEMBL/PubChem] --> B(Data Acquisition Module)
    B --> C{PostgreSQL Database}
    C --> D(Data Processing & Standardization)
    D --> E(RDKit Feature Calculation)
    E --> F[Machine Learning Models]
    F --> C
    C --> G[Plotly Dash Web Interface]
    User((User Input SMILES)) --> G
    G --> F
```

## 📁 Project Structure

The project is structured following enterprise-level software engineering principles to ensure modularity, scalability, and maintainability.

```text
ADCEP Root
├── app/                      # Web application (Plotly Dash)
│   ├── app.py                # Main application entry point
│   ├── callbacks.py          # Dashboard interactivity logic
│   ├── layout.py             # UI structure and components
│   └── assets/               # CSS, fonts, and static assets
├── config/                   # Configuration management
│   ├── config.py             # Environment variable loading
│   └── logging_config.yaml   # Centralized logging rules
├── data/                     # Local data storage (raw/processed)
├── notebooks/                # Jupyter notebooks for EDA
├── scripts/                  # Utility automation scripts
└── src/                      # Core Backend Modules
    └── adcep/
        ├── data_acquisition/ # Interfacing with external APIs
        ├── modeling/         # Model training & inference registry
        ├── processing/       # RDKit standardization and prep
        └── utils/            # Shared database and cheminformatics utils
```

## 🛠️ Technology Stack

| Domain | Technologies Used |
| :--- | :--- |
| **Language** | Python 3.11+ |
| **Web Frontend** | Plotly Dash, Dash Bootstrap Components |
| **Cheminformatics** | RDKit, chembl_webresource_client |
| **Machine Learning** | Scikit-learn, Joblib |
| **Database** | PostgreSQL, SQLAlchemy, psycopg2 |
| **Deployment** | Docker, Gunicorn |

## 💡 Usage (Architectural Concept)

The platform is designed to run locally or in a containerized environment. A typical workflow involves:
1.  **Ingestion:** Running `data_acquisition` modules to pull target data.
2.  **Training:** Executing pipelines in `modeling` securely tracking metrics.
3.  **Visualization:** Launching `app.py` to explore the compound space in the browser.

---
*Architected and Engineered by [Shaurya Dobhal](https://github.com/shauryadobhal)*