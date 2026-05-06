# Credit Risk Prediction Pipeline

End-to-end machine learning project for credit default risk prediction using the Give Me Some Credit dataset.

This repository includes:
- Day 1: Exploratory data analysis and preprocessing
- Day 2: Model training (Logistic Regression, Random Forest, XGBoost) with SHAP explainability
- Day 3: Streamlit web app for interactive credit risk assessment

## Project Highlights

- Dataset: `credit_train_raw.csv` and `credit_test_raw.csv`
- Best model family: tree-based models (Random Forest and XGBoost)
- Class imbalance handling: SMOTE
- Explainability: SHAP values
- Web UI: Streamlit

## Repository Structure

- `01_eda_preprocessing.py`: data cleaning, feature engineering, visualizations
- `02_model_training.py`: training, evaluation, SHAP analysis, model artifact export
- `02_visualization_regeneration.py`: plotting fixes/refinements
- `streamlit_app.py`: Streamlit inference app
- `requirements.txt`: project dependencies
- `credit_train_clean.csv`: cleaned dataset generated from Day 1
- `random_forest_model.pkl`, `xgboost_model.pkl`, `standard_scaler.pkl`, `feature_list.pkl`: saved model artifacts

## Tech Stack

- Python 3.10+
- pandas, numpy
- scikit-learn, xgboost, imbalanced-learn
- shap, matplotlib, seaborn
- streamlit

## Quick Start

### 1. Clone and enter project

```bash
git clone <your-repo-url>
cd <your-repo-folder>
```

### 2. Create virtual environment

Windows (PowerShell):

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

macOS/Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

## Run Pipeline

### Step A: EDA + preprocessing

```bash
python 01_eda_preprocessing.py
```

Generated outputs include:
- `credit_train_clean.csv`
- `eda_overview.png`

### Step B: Model training + explainability

```bash
python 02_model_training.py
```

Generated outputs include:
- `random_forest_model.pkl`
- `xgboost_model.pkl`
- `standard_scaler.pkl`
- `feature_list.pkl`
- `model_results_overview.png`
- `shap_importance_bar.png`

### Step C: Launch Streamlit app

```bash
streamlit run streamlit_app.py
```

Then open the local URL shown in your terminal (usually `http://localhost:8501`).

## Input Features Used in App

- Revolving utilization
- Late payment history (30-59, 60-89, 90+ days)
- Age
- Monthly income
- Debt ratio
- Number of dependents
- Open credit lines/loans
- Real estate loans/lines

## Notes

- Ensure model files (`random_forest_model.pkl` and `feature_list.pkl`) are present before launching `streamlit_app.py`.
- If running scripts from a different working directory, use absolute paths or run from project root.

## Suggested GitHub Repository Name

- `credit-risk-prediction-pipeline`

## License

Use an appropriate license before public release (for example MIT).