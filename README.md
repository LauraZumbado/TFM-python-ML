# Daily Tourism Demand Forecasting Using Mobility Data in Vila-seca and Salou, Spain

**Machine Learning | Time Series Forecasting | Python | Data Analytics | Mobility Analytics**

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Business Problem and Objectives](#2-business-problem-and-objectives)
3. [Study Area](#3-study-area)
4. [Dataset and Data Sources](#4-dataset-and-data-sources)
5. [Data Processing and Feature Engineering](#5-data-processing-and-feature-engineering)
6. [Exploratory Data Analysis](#6-exploratory-data-analysis)
7. [Machine Learning Methodology](#7-machine-learning-methodology)
8. [Temporal Validation Strategy](#8-temporal-validation-strategy)
9. [Model Evaluation and Results](#9-model-evaluation-and-results)
10. [Results Visualization and Analysis](#10-results-visualization-and-analysis)
11. [Research Tables and Evaluation Metrics](#11-research-tables-and-evaluation-metrics)
12. [Technologies and Libraries](#12-technologies-and-libraries)
13. [Repository Structure](#13-repository-structure)
14. [How to Run the Project](#14-how-to-run-the-project)
15. [Research Scope and Limitations](#15-research-scope-and-limitations)
16. [Author](#16-author)

---

## 1. Project Overview

This project develops a data-driven approach to forecasting daily tourism demand in Vila-seca and Salou, two municipalities located on the Mediterranean coast of Catalonia, Spain.

The main objective is to investigate how historical tourism demand, temporal patterns, and mobility indicators can contribute to forecasting tourism activity.

The project integrates tourism accommodation data and aggregated mobility information to develop and evaluate different forecasting approaches using Python, statistical methods, and Machine Learning techniques.

The analysis covers the period from **January 2022 to December 2024**, with a particular focus on temporal validation and the evaluation of predictive performance.

The research compares two complementary approaches:

- **Micro Approach:** Combines historical tourism demand, calendar information, and lagged mobility indicators.
- **Macro Approach:** Uses historical tourism demand and calendar information without relying on future observed mobility indicators.

The final models are evaluated on an independent temporal test period corresponding to 2024.

## 2. Business Problem and Objectives

Tourism demand is characterized by seasonal fluctuations, weekly patterns, holidays, and changes in visitor mobility.

Accurately forecasting tourism demand can support:

- Tourism planning and destination management.
- Resource allocation and operational planning.
- Understanding seasonal tourism patterns.
- Data-driven decision-making for local destinations.
- Analysis of the relationship between mobility and tourism activity.

### Project Objectives

- Analyze historical tourism demand patterns.
- Explore the relationship between mobility indicators and tourism activity.
- Develop predictive models using historical and calendar-based features.
- Compare Micro and Macro forecasting approaches.
- Evaluate model performance using temporal validation.
- Assess the incremental contribution of mobility information.
- Identify the most suitable forecasting strategy based on historical evaluation.

## 3. Study Area

The geographical scope includes two municipalities in Catalonia, Spain:

- **Vila-seca**
- **Salou**

Both municipalities are analyzed jointly to construct a consolidated daily tourism demand series.

The study focuses on the relationship between tourism accommodation activity and aggregated mobility patterns across the two destinations.

## 4. Dataset and Data Sources

The project integrates two main categories of information.

### 4.1 Tourism Accommodation Data

The target variable is constructed from the daily number of overnight stays corresponding to non-resident visitors (`No Resident`) in Vila-seca and Salou.

This variable is used as a proxy for daily tourism demand.

It is important to distinguish between overnight stays and the number of individual tourists: the target measures accommodation activity rather than unique visitors.

### 4.2 Mobility Data

Aggregated mobility information is used to investigate the relationship between movements and tourism demand.

The engineered mobility indicators include:

- Total incoming trips.
- Total outgoing trips.
- Incoming and outgoing travel distance.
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

### Data Availability

Original municipal source files are not included in this repository.

The datasets must be obtained from their respective sources and placed in a local `data/` directory before executing the complete data-processing pipeline.

Processed datasets containing municipal source information are also excluded from the public repository.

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
9. Preparation of model-ready datasets.

### 5.1 Historical Demand Features

Historical demand information is used to capture temporal dependencies and recurring patterns.

The engineered features include:

- Lagged demand observations.
- Rolling averages.
- Rolling standard deviations.
- Historical demand trends.

### 5.2 Calendar Features

Calendar information is incorporated to capture temporal seasonality:

- Year, month and day.
- Day of the week.
- Day of the year.
- Week of the year.
- Weekend indicators.
- Spanish and Catalan public holidays.
- Tourism season classification.

### 5.3 Mobility Features

Mobility indicators are incorporated into the Micro approach.

These include:

- Incoming and outgoing trips.
- Incoming and outgoing travel distance.
- Geographic diversity indicators.
- Lagged mobility observations.

Lagged and rolling features are constructed using historical information to prevent temporal data leakage.

## 6. Exploratory Data Analysis

Exploratory Data Analysis (EDA) investigates the main characteristics of tourism demand and mobility information.

The analysis includes:

- Distribution of daily tourism demand.
- Temporal evolution of overnight stays.
- Monthly and weekly seasonality.
- Differences between tourism seasons.
- Correlations between mobility indicators and tourism demand.
- Identification of temporal patterns and anomalies.

The EDA also investigates whether mobility information provides incremental predictive value.

## 7. Machine Learning Methodology

Two complementary forecasting approaches are developed and evaluated.

### 7.1 Micro Approach

The Micro approach incorporates:

- Historical tourism demand.
- Calendar information.
- Lagged mobility indicators.

Its objective is to evaluate how short-term historical patterns and mobility information contribute to daily demand forecasting.

Models explored during development include:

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

### 7.3 Mobility Contribution Analysis

A controlled ablation experiment evaluates the incremental contribution of mobility information.

Two configurations are compared:

- Historical demand + Calendar.
- Historical demand + Calendar + Mobility.

During temporal development validation, the MAE decreased from 501.95 to 310.12 when mobility features were incorporated.

This represents an approximate **38.22% reduction in MAE** in the evaluated development configuration.

The ablation analysis helps quantify the predictive contribution of mobility indicators without interpreting the relationship as causal.

## 8. Temporal Validation Strategy

A chronological validation strategy is implemented to preserve the temporal structure of the data and prevent information leakage.

### 8.1 Development and Evaluation Periods

| Period | Purpose |
|---|---|
| 2022–2023 | Model development, validation and selection |
| 2024 | Independent temporal evaluation |

### 8.2 Micro Validation

Three temporal folds are used during development:

- Fold 1: January–April 2023.
- Fold 2: May–August 2023.
- Fold 3: September–December 2023.

### 8.3 Macro Validation

Three temporal backtesting folds are used:

- Fold 1: April–June 2023.
- Fold 2: July–September 2023.
- Fold 3: October–December 2023.

The final model configurations are selected using development-period validation results.

The 2024 evaluation period is not used as a model selection criterion.

This separation provides a more realistic assessment of the models' ability to generalize to unseen future observations.

## 9. Model Evaluation and Results

Model performance is evaluated using the following metrics:

| Metric | Description |
|---|---|
| MAE | Mean Absolute Error |
| RMSE | Root Mean Squared Error |
| R² | Coefficient of Determination |
| MAPE | Mean Absolute Percentage Error |
| sMAPE | Symmetric Mean Absolute Percentage Error |
| WAPE | Weighted Absolute Percentage Error |

### 9.1 Final Model Performance — 2024

The final models were evaluated using the same temporal evaluation period.

| Metric | Micro | Macro |
|---|---:|---:|
| Selected model | OOF NNLS Ensemble | Prophet Flexible |
| MAE | 245.07 | 638.87 |
| RMSE | 332.87 | 940.87 |
| R² | 0.9856 | 0.8854 |
| MAPE | 7.81% | 19.96% |
| sMAPE | 7.89% | 17.73% |
| WAPE | 6.22% | 16.23% |
| Observations | 362 | 362 |

### 9.2 Key Findings

- The Micro approach achieved lower prediction errors in the 2024 evaluation.
- The OOF NNLS ensemble achieved an R² of 0.9856.
- The Macro approach provided an alternative forecasting strategy based on historical demand and calendar patterns.
- The development experiments identified an incremental contribution from mobility features.
- The controlled mobility ablation experiment showed an improvement in predictive performance during temporal development validation.

These results highlight the potential value of integrating mobility indicators into tourism demand forecasting.

**Important:** The 2024 results represent an independent historical temporal evaluation. They should not be interpreted as a guarantee of future forecasting performance.

## 10. Results Visualization and Analysis

This section presents the main visual outputs generated throughout the research process.

### 10.1 Exploratory Data Analysis (EDA)

Analysis of tourism demand distribution, temporal evolution and seasonal patterns.

**Tourism Demand Evolution**

![Tourism demand evolution](results/figures/01_datos_eda/Figura_B3_evolucion_temporal_target.png)

Additional visualizations:

- [Demand distribution](results/figures/01_datos_eda/Figura_B1_distribucion_target.png)
- [Log-transformed demand distribution](results/figures/01_datos_eda/Figura_B2_distribucion_log_target.png)
- [Monthly demand](results/figures/01_datos_eda/Figura_C1_demanda_mes.png)
- [Weekly demand](results/figures/01_datos_eda/Figura_C2_demanda_dia_semana.png)
- [Monthly boxplot](results/figures/01_datos_eda/Figura_C3_boxplot_mensual.png)

[Explore all EDA figures](results/figures/01_datos_eda/)

### 10.2 Mobility Analysis

Exploration of the relationship between mobility indicators and tourism demand.

**Mobility Correlation Analysis**

![Mobility correlation](results/figures/02_movilidad/Figura_D1_correlacion_movilidad_target.png)

Additional visualization:

- [Tourism demand and mobility evolution](results/figures/02_movilidad/Figura_D2_evolucion_demanda_movilidad.png)

[Explore mobility figures](results/figures/02_movilidad/)

### 10.3 Mobility Contribution Validation

Controlled ablation analysis to evaluate the incremental predictive contribution of mobility features.

**Mobility Ablation Analysis**

![Mobility ablation](results/figures/03_validacion_movilidad/Figura_E1_ablation_mae_movilidad.png)

Additional visualizations:

- [Mobility ablation across validation folds](results/figures/03_validacion_movilidad/Figura_E2_ablation_movilidad_folds.png)
- [Mobility feature families](results/figures/03_validacion_movilidad/Figura_E3_familias_movilidad.png)

[Explore mobility validation results](results/figures/03_validacion_movilidad/)

### 10.4 Micro Model Evaluation

Evaluation of the final OOF NNLS ensemble and comparison against baseline models.

**Micro Model Predictions — 2024**

![Micro predictions](results/figures/04_micro/Figura_J3_real_vs_micro_2024.png)

Additional visualizations:

- [Micro MAE by validation fold](results/figures/04_micro/Figura_J1_micro_mae_por_fold.png)
- [Micro model versus baselines — 2024](results/figures/04_micro/Figura_J2_micro_vs_baselines_2024.png)

[Explore Micro results](results/figures/04_micro/)

### 10.5 Macro Model Evaluation

Evaluation of the Prophet Flexible forecasting approach.

**Macro Model Predictions — 2024**

![Macro predictions](results/figures/05_macro/Figura_J7_real_vs_macro_2024.png)

[Explore Macro results](results/figures/05_macro/)

### 10.6 Model Diagnostics

Analysis of prediction errors, residual distributions and model behavior.

**Micro Residual Diagnostics — 2024**

![Micro residual diagnostics](results/figures/06_diagnosticos/Figura_J6_residuos_micro_2024.png)

Additional visualizations:

- [Monthly Micro prediction errors](results/figures/06_diagnosticos/Figura_J4_error_micro_mensual_2024.png)
- [Micro errors by demand level](results/figures/06_diagnosticos/Figura_J5_error_micro_por_nivel_demanda.png)
- [Standardized Linear Regression coefficients](results/figures/06_diagnosticos/Figura_K1_coeficientes_lr_estandarizados.png)

[Explore diagnostic figures](results/figures/06_diagnosticos/)

## 11. Research Tables and Evaluation Metrics

Detailed statistical summaries, model comparisons and evaluation outputs are available in the repository.

### 11.1 Descriptive and Exploratory Analysis

- [Dataset summary](results/tables/Tabla_A1_resumen_dataset.csv)
- [Target descriptive statistics](results/tables/Tabla_A2_estadisticos_target.csv)
- [Monthly tourism demand](results/tables/Tabla_C1_demanda_por_mes.csv)
- [Demand by day of the week](results/tables/Tabla_C2_demanda_por_dia_semana.csv)

### 11.2 Mobility Analysis and Validation

- [Target and mobility correlations](results/tables/Tabla_D1_correlaciones_target_movilidad.csv)
- [Mobility ablation results](results/tables/Tabla_E1_ablation_movilidad.csv)
- [Mobility ablation by validation fold](results/tables/Tabla_E2_ablation_movilidad_folds.csv)
- [Mobility feature family comparison](results/tables/Tabla_E3_familias_movilidad.csv)

### 11.3 Final Model Evaluation

- [Final model comparison — 2024](results/tables/Tabla_F1_modelos_finales_2024.csv)
- [Micro MAE by validation fold](results/tables/Tabla_J1_micro_mae_por_fold.csv)
- [Micro versus baselines — 2024](results/tables/Tabla_J2_micro_vs_baselines_2024.csv)
- [Micro predictions — 2024](results/tables/Tabla_J3_predicciones_micro_2024.csv)
- [Micro monthly prediction errors](results/tables/Tabla_J4_error_micro_mensual_2024.csv)
- [Micro errors by demand level](results/tables/Tabla_J5_error_micro_por_nivel_demanda.csv)
- [Macro predictions — 2024](results/tables/Tabla_J6_predicciones_macro_2024.csv)
- [Standardized Linear Regression coefficients](results/tables/Tabla_K1_coeficientes_lr_estandarizados.csv)

### 11.4 Evaluation Metrics and Benchmarks

The following files contain the detailed evaluation results:

- [Micro benchmark — 2024](results/metrics/exp07_micro_benchmark_2024.csv)
- [Macro benchmark — 2024](results/metrics/exp07_macro_benchmark_2024.csv)
- [Micro temporal cross-validation summary](results/metrics/exp07_micro_cv_summary.csv)
- [Macro temporal backtesting summary](results/metrics/exp07_macro_cv_summary.csv)
- [Final model evaluation summary](results/metrics/exp07_respuesta_final.txt)

[Explore all evaluation metrics](results/metrics/)

## 12. Technologies and Libraries

The project uses the following technologies and Python libraries.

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
| Model Persistence | Joblib |
| Development Environment | Jupyter Notebook, Google Colab, Visual Studio Code |

## 13. Repository Structure

The repository is organized into documentation, notebooks and generated research outputs.

```text
TFM-python-ML/
│
├── README.md
├── requirements.txt
├── .gitignore
│
├── notebooks/
│   └── 13 TFM_CODIGO_FINAL_DEFINITIVO_CORREGIDO.ipynb
│
└── results/
    │
    ├── figures/
    │   ├── 01_datos_eda/
    │   ├── 02_movilidad/
    │   ├── 03_validacion_movilidad/
    │   ├── 04_micro/
    │   ├── 05_macro/
    │   └── 06_diagnosticos/
    │
    ├── tables/
    │
    └── metrics/
```

### Main Components

- `notebooks/`: Final Python implementation of the research pipeline.
- `results/figures/`: Generated visualizations and diagnostic plots.
- `results/tables/`: Descriptive statistics, model comparisons and prediction tables.
- `results/metrics/`: Model benchmarks, temporal validation summaries and final evaluation metrics.
- `requirements.txt`: Python dependencies required to run the project.
- `README.md`: Project documentation and research overview.

Original municipal datasets are not included in the public repository.

## 14. How to Run the Project

### 14.1 Requirements

Python 3.10 or a compatible environment is recommended.

The project dependencies are listed in `requirements.txt`.

### Step 1. Clone the Repository

```bash
git clone https://github.com/LauraZumbado/TFM-python-ML.git

cd TFM-python-ML
```

### Step 2. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate the environment.

**Windows:**

```bash
.venv\Scripts\activate
```

**Linux / macOS:**

```bash
source .venv/bin/activate
```

### Step 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4. Prepare the Data

Create a `data/` directory in the project root.

Place the required original municipal CSV files inside this directory, preserving the expected filename patterns.

The notebook searches recursively within this directory, so subfolders can also be used.

The original datasets must be obtained independently from their respective sources.

### Step 5. Execute the Notebook

Open the notebook using one of the following environments:

- Jupyter Notebook.
- JupyterLab.
- Google Colab.
- Visual Studio Code.

Execute the notebook cells in the required order to reproduce the data preparation, feature engineering, model evaluation and results generation.

The notebook generates the corresponding outputs in the `outputs_tfm_final/` directory.

## 15. Research Scope and Limitations

This project is an academic research exercise based on historical data from 2022–2024.

The following considerations apply:

- The target variable represents non-resident overnight stays and is used as a proxy for tourism demand.
- Overnight stays do not represent the number of unique tourists or bicycle trips.
- The geographical scope is limited to Vila-seca and Salou.
- The available historical period limits the analysis of long-term annual seasonality.
- The 2024 evaluation represents a historical temporal test, not a guarantee of future forecasting performance.
- Mobility features are lagged to avoid using future observed mobility information.
- Model coefficients and correlations are not interpreted as evidence of causal relationships.
- The availability and completeness of the original municipal datasets may affect reproducibility.

The project focuses on predictive performance and the potential value of mobility information as an additional source of explanatory variables.

## 16. Author

**Laura Zumbado**

Data Analytics | Machine Learning | Data Engineering

Master's Degree in Big Data & Analytics — EAE Business School, Barcelona.

GitHub: [https://github.com/LauraZumbado](https://github.com/LauraZumbado)

Project Repository: [TFM-python-ML](https://github.com/LauraZumbado/TFM-python-ML)

---

*Academic project developed as part of the Master's Final Project (TFM).* 
