# AI-Based Trading Probability Classification

A machine-learning application that evaluates structured market conditions and classifies trading setups into higher- and lower-probability categories.

The project explores how machine learning can be applied to trading analysis by processing selected market features and generating a model prediction.

## Project Overview

The application accepts market conditions through an interactive Streamlit interface, processes the inputs using a trained classification model, and displays the resulting prediction and model score.

## Features

- Interactive trading setup input form.
- Market context selection, including trend and break-of-structure direction.
- Liquidity sweep and key-level inputs.
- Volatility and trading-session selection.
- Premium, discount, and equilibrium zone selection.
- Machine-learning classification output.
- Model feature-importance display.
- FastAPI prediction endpoint.

## Technology Stack

- Python
- Streamlit
- FastAPI
- Scikit-learn
- Pandas
- NumPy
- Joblib
- Plotly

## Project Structure

```text
trade-ai-dashboard/
│
├── .devcontainer/
│   └── devcontainer.json
│
├── app.py
├── frontend.py
├── model_features.pkl
├── trade_probability_model.pkl
├── requirements.txt
└── README.md
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/lmakurai/trade-ai-dashboard.git
cd trade-ai-dashboard
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it:

**Windows**
```bash
.venv\Scripts\activate
```

**Linux/macOS**
```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Streamlit application

```bash
streamlit run frontend.py
```

### 5. Run the FastAPI backend separately

```bash
uvicorn app:app --reload
```

The API documentation is available at `/docs` while the backend is running.

## Model Information

The application uses a serialized machine-learning classification model and a saved feature-column definition.

The current repository contains the trained model artifacts. The original training dataset, complete training pipeline, and model evaluation report are not included in this repository.

The model output should be treated as an experimental classification estimate, not a guarantee of trade success or a substitute for independent trading analysis.

## Future Improvements

- Add the model training and evaluation pipeline.
- Document dataset sources and feature engineering.
- Report classification metrics and validation methodology.
- Validate probability calibration.
- Improve prediction explainability.
- Add automated tests and API input validation.

## Author

**Lemmy Goodlive**

[GitHub Profile](https://github.com/lmakurai)
