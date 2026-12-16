# TFM-python-ML

# Daily Tourism Demand Forecasting for Bicycle Mobility in Vila-seca and Salou, Spain

**Machine Learning | Time Series Forecasting | Python | Data Analytics**

## 1. Project Overview

This project develops a data-driven approach to forecasting daily tourism demand in Vila-seca and Salou, two municipalities located on the Mediterranean coast of Catalonia, Spain.

The main objective is to investigate how historical tourism demand, temporal patterns, and mobility indicators can contribute to forecasting tourism activity.

The project combines tourism accommodation data and aggregated mobility information to develop and evaluate different forecasting approaches using Python and Machine Learning techniques.

The analysis covers the period from **January 2022 to December 2024**, with a specific focus on temporal validation and the evaluation of predictive performance.

## 2. Business Problem and Objectives

Tourism demand is characterized by seasonal fluctuations, weekly patterns, holidays, and changes in visitor mobility.

Accurately forecasting demand can support:
- Tourism planning and destination management.
- Resource allocation and operational planning.
- Understanding seasonal tourism patterns.
- Data-driven decision-making for local destinations.

### Project objectives

- Analyze historical tourism demand patterns.
- Explore the relationship between mobility indicators and tourism activity.
- Develop predictive models using historical and calendar-based features.
- Compare Micro and Macro forecasting approaches.
- Evaluate model performance using temporal validation.
- Assess the incremental contribution of mobility information.

## 3. Study Area

The geographical scope includes two municipalities in Catalonia, Spain:

- **Vila-seca**
- **Salou**

The municipalities are analyzed jointly to construct a consolidated daily tourism demand series.

## 4. Dataset and Data Sources

The project integrates two main categories of information:

### 4.1 Tourism Accommodation Data

The target variable is constructed from the daily number of overnight stays (`people_count`) corresponding to non-resident visitors (`No Resident`) in Vila-seca and Salou.

This variable is used as a proxy for daily tourism demand.

### 4.2 Mobility Data

Mobility information is aggregated by date to construct indicators such as:

- Total incoming trips.
- Total outgoing trips.
- Total incoming and outgoing travel distance.
- Number of distinct municipalities of origin or destination.

Incoming mobility represents trips directed towards Vila-seca and Salou, while outgoing mobility captures trips departing from these destinations.

### 4.3 Dataset Coverage

| Indicator | Value |
|---|---:|
| Start date | January 1, 2022 |
| End date | December 31, 2024 |
| Calendar days | 1,096 |
| Days with observed target | 1,085 |
| Days without observed target | 11 |
| Geographic scope | Vila-seca + Salou |

Missing target observations are explicitly identified and are not interpolated.

**Data availability:** Original municipal source files are not included in this repository. They must be obtained from their respective sources and placed in the local `data/` directory before executing the complete data-processing pipeline.

## 5. Data Processing and Feature Engineering

The data preparation pipeline includes:

1. Data consolidation and integration.
2. Duplicate detection and removal.
3. CSV validation and correction of malformed records.
4. Daily aggregation of tourism accommodation data.
5. Daily aggregation of mobility indicators.
6. Temporal alignment of the datasets.
7. Identification of missing observations.
8. Feature engineering.

### Engineered Features

**Historical demand**
- Lag features: 1, 7, 14 and 30 days.
- Rolling mean: 7, 14 and 30 days.
- Rolling standard deviation: 7, 14 and 30 days.

**Calendar features**
- Year, month and day.
- Day of the week.
- Day of the year.
- Week of the year.
- Weekends.
- Spanish and Catalan public holidays.
- Tourism season classification.

**Mobility features**
- Incoming and outgoing trips.
- Incoming and outgoing distance.
- Number of distinct municipalities.
- One-day lagged mobility indicators.

Lagged and rolling features are constructed to prevent temporal data leakage.

## 6. Exploratory Data Analysis (EDA)

Exploratory analysis investigates:

- Distribution of daily tourism demand.
- Temporal evolution of overnight stays.
- Monthly and weekly seasonality.
- Differences between tourism seasons.
- Correlations between mobility indicators and tourism demand.

The analysis also investigates whether mobility information provides incremental predictive value.

## 7. Machine Learning Methodology

Two complementary forecasting approaches are developed.

### 7.1 Micro Approach

The Micro approach incorporates historical tourism demand, calendar information, and lagged mobility indicators.

The objective is to evaluate how short-term historical patterns and mobility information contribute to daily demand forecasting.

Models explored include:

- Linear Regression.
- Ridge Regression.
- ElasticNet.
- Random Forest.
- Extra Trees.
- XGBoost.
- LightGBM.
- CatBoost.
- HistGradientBoosting.

The final Micro model uses an **Out-of-Fold (OOF) Non-Negative Least Squares (NNLS) ensemble**, combining model predictions through non-negative weights.

### 7.2 Macro Approach

The Macro approach focuses on historical tourism demand and calendar-related patterns without relying on future observed mobility information.

Models and forecasting techniques explored include:

- Seasonal Naive.
- Holt-Winters / Exponential Smoothing.
- Prophet.
- Fourier-based regression with Ridge regularization.

The final Macro model is **Prophet Flexible**.

## 8. Temporal Validation Strategy

A chronological validation strategy is implemented to preserve the temporal structure of the data and prevent information leakage.

| Period | Purpose |
|---|---|
| 2022–2023 | Model development, validation and selection |
| 2024 | Independent temporal evaluation |

### Micro validation

Three temporal folds are used during development:

- January–April 2023.
- May–August 2023.
- September–December 2023.

### Macro validation

Three backtesting folds are used:

- April–June 2023.
- July–September 2023.
- October–December 2023.

The final model configurations are selected using development-period validation results. The 2024 evaluation period is not used as a model selection criterion.

## 9. Model Evaluation and Results

Model performance is evaluated using:

- MAE (Mean Absolute Error).
- RMSE (Root Mean Squared Error).
- R² (Coefficient of Determination).
- MAPE (Mean Absolute Percentage Error).
- sMAPE (Symmetric Mean Absolute Percentage Error).
- WAPE (Weighted Absolute Percentage Error).

### Final Model Performance — 2024

| Metric | Micro | Macro |
|---|---:|---:|
| Selected model | OOF NNLS Ensemble | Prophet Flexible |
| MAE | 245.07 | 638.87 |
| RMSE | 332.87 | 940.87 |
| R² | 0.9856 | 0.8854 |
| MAPE | 7.81% | 19.96% |
| sMAPE | 7.89% | 17.73% |
| WAPE | 6.22% | 16.23% |

*Evaluation based on 362 observed target days in 2024.*

### Key Findings

- The Micro approach achieved lower prediction errors in the 2024 evaluation.
- The OOF NNLS ensemble achieved an R² of 0.9856.
- The Macro approach provided an alternative forecasting strategy based on historical demand and calendar patterns.
- The development experiments identified an incremental contribution from mobility features.

In particular, the controlled mobility ablation experiment (Experiment 05) showed a **38.22% reduction in MAE** when mobility information was incorporated into the evaluated configuration during temporal validation.

These findings highlight the potential value of integrating mobility indicators into tourism demand forecasting.

## 10. Technologies and Libraries

The project uses the following technologies:

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Data Manipulation | Pandas, NumPy |
| Data Processing | DuckDB |
| Data Visualization | Matplotlib |
| Machine Learning | Scikit-learn |
| Gradient Boosting | XGBoost, LightGBM, CatBoost |
| Time Series Forecasting | Prophet, Statsmodels |
| Model Optimization | Optuna |
| Model Interpretability | SHAP |
| Calendar and Holidays | Holidays |
| Development Environment | Jupyter Notebook, Google Colab, Visual Studio Code |

## 11. Repository Structure

The main project notebook and its generated outputs are organized around the following components:

```text
TFM-python-ML/
│
├── README.md
├── .gitignore
│
├── 13 TFM_CODIGO_FINAL_DEFINITIVO_CORREGIDO.ipynb
│
├── outputs_tfm_final/
│   ├── figuras/
│   ├── tablas/
│   ├── dataset_modelado_final.csv
│   └── model evaluation outputs
│
└── data/
    └── Original municipal datasets (not included)
```

The `outputs_tfm_final/` directory contains generated tables, figures, evaluation metrics and intermediate datasets.

## 12. How to Run the Project

### Requirements

Python 3.10 or a compatible environment is recommended. The exact dependency versions should be established in the project requirements file.

### Step 1. Clone the repository

```bash
git clone https://github.com/LauraZumbado/TFM-python-ML.git

cd TFM-python-ML
```

### Step 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate the environment:

Windows:

```bash
.venv\Scripts\activate
```

Linux / macOS:

```bash
source .venv/bin/activate
```

### Step 3. Install dependencies

```bash
pip install pandas numpy matplotlib duckdb holidays prophet pmdarima xgboost lightgbm optuna shap catboost scikit-learn statsmodels joblib
```

### Step 4. Prepare the data

Create a `data/` directory in the project root and place the required original municipal CSV files inside it, preserving the expected filename patterns.

The notebook searches recursively within this directory.

### Step 5. Execute the notebook

Open the notebook using Jupyter Notebook, JupyterLab, Google Colab or Visual Studio Code.

Execute the cells in the required order to reproduce the data preparation, feature engineering, model evaluation and results generation.

## 13. Research Scope and Limitations

This project is an academic research exercise based on historical data from 2022–2024.

The following considerations apply:

- The target variable represents non-resident overnight stays and is used as a proxy for tourism demand.
- The geographical scope is limited to Vila-seca and Salou.
- The available historical period limits the analysis of long-term annual seasonality.
- The 2024 evaluation represents a historical temporal test, not a guarantee of future forecasting performance.
- Mobility features are lagged to avoid using future observed mobility information.
- Model coefficients and correlations are not interpreted as evidence of causal relationships.

## 14. Author

**Laura Zumbado**

Data Analytics | Machine Learning | Data Engineering

Master's Degree in Big Data & Analytics — EAE Business School, Barcelona.

GitHub: https://github.com/LauraZumbado

---

*Academic project developed as part of the Master's Final Project (TFM).* 
