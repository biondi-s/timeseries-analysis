# Time Series Analysis Project (Data Science Master)

This repository contains the capstone-style time series forecasting project I completed during my Data Science Master. The work focuses on building, validating, and comparing multiple forecasting approaches (statistical and deep learning) on an hourly time series, integrating exogenous signals such as holidays and COVID-19 indicators, and producing a final submission file for evaluation.

The project is organized as a set of Jupyter notebooks that walk through the full pipeline: data ingestion and preprocessing, feature engineering, model training, forecasting, and model comparison. The outputs are stored in the `data/` and `submission/` folders.

---

## Objectives

- Build a clean, reproducible pipeline for time series forecasting.
- Engineer exogenous features (calendar and external signals) to improve predictive accuracy.
- Train and compare multiple modeling families:
  - SARIMAX (statistical)
  - Unobserved Components Model (UCM, statistical, R/KFAS)
  - LSTM (deep learning)
- Produce forecast files and a final submission-ready CSV.

---

## Project Structure

- `README.md`  
  This documentation.
- `requirements.txt`  
  Python dependencies.
- `data/`  
  Raw, intermediate, and output datasets:
  - `hourly.csv` and `daily.csv`: processed time series at hourly and daily granularity.
  - `exog.csv`: calendar-based exogenous variables (holidays, etc.).
  - `covid_italy.csv`: external signal data (cases/deaths).
  - `predictions_sarimax.csv`, `predictions_lstm.csv`, `predictions_ucm.csv`: model outputs.
  - `TrainingSet.csv`, `SDMTSA_839358_1.csv`: original training set and reference submission format.
- `scripts/`  
  Analysis notebooks:
  - `preprocess.ipynb`: data loading and feature engineering.
  - `arima.ipynb`: SARIMAX modeling with exogenous variables.
  - `lstm.ipynb`: LSTM forecasting workflow.
  - `ucm.ipynb`: Unobserved Components Model (R/KFAS).
  - `comparison.ipynb`: model comparison and final output preparation.

---

## Data Overview

The project works with a time series of a single target variable (`value`) indexed by `date_time`. The pipeline uses multiple data sources:

- **Main time series**:
  - `hourly.csv`: hourly time series (17,544 rows).
  - `daily.csv`: daily aggregated time series (730 rows).
- **Exogenous features** (`exog.csv`):
  - Binary flags for holidays and specific calendar events (e.g., Dec 24/25/26, Jan 1/6, Easter-related, weekends).
- **External signals**:
  - `covid_italy.csv`: daily cases and deaths, used as additional regressors.

The preprocessing notebook standardizes timestamps, aggregates data, and aligns exogenous regressors with the target series.

---

## Modeling Approach

### 1) SARIMAX (scripts/arima.ipynb)
- Stationarity checks (ADF test), seasonal decomposition, and ACF/PACF analysis.
- SARIMAX with exogenous regressors.
- Outputs: `data/predictions_sarimax.csv`.

### 2) LSTM (scripts/lstm.ipynb)
- Scaling and windowed sequence generation.
- LSTM network built with Keras.
- Outputs: `data/predictions_lstm.csv`.

### 3) Unobserved Components Model (scripts/ucm.ipynb)
- Implemented in R using the `KFAS` package.
- Trend + seasonal components using state-space modeling.
- Outputs: `data/predictions_ucm.csv`.

### 4) Model Comparison (scripts/comparison.ipynb)
- Consolidates predictions from all models.
- Produces the final submission file in the required format.

---

## How to Run

### 1) Create a Python environment

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### 2) Launch Jupyter

```bash
jupyter lab
```

Then run notebooks in this order:

1. `scripts/preprocess.ipynb`
2. `scripts/arima.ipynb`
3. `scripts/lstm.ipynb`
4. `scripts/ucm.ipynb` (R kernel required)
5. `scripts/comparison.ipynb`

### 3) R dependencies for `ucm.ipynb`

Install the following packages in R:

```r
install.packages(c("KFAS", "xts", "anytime", "readxl", "Metrics"))
```

---

## Reproducibility Notes

- Some notebook cells contain absolute file paths from earlier environments.  
  Update them to point to your local `data/` folder before running.
- The project assumes all CSV files are stored under `data/`.
- The R notebook (`ucm.ipynb`) requires an R kernel (e.g., IRkernel).

---

## Outputs

- `data/predictions_sarimax.csv`
- `data/predictions_lstm.csv`
- `data/predictions_ucm.csv`
- `submission/SDMTSA_839358_1.csv` (final)
- `submission/SDMTSA_839358_1.pdf` (final report)

---

## Suggested Next Steps

- Add a configuration file to centralize data paths.
- Add metrics comparison in `comparison.ipynb` for automated evaluation.
- Convert notebooks into reusable scripts or a Python package.

---

## Author

This project was developed as part of my Data Science Master program and reflects a complete end-to-end workflow for time series forecasting, from raw data to validated submission.
