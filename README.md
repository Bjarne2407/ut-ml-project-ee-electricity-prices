# Forecasting Estonian electricity prices

Team project for Machine Learning (MTAT.03.227) at the University of Tartu,
autumn 2026.

We try to predict the hourly day-ahead electricity price in Estonia for the
next three days and compare a few models against a simple baseline.

Team: Alexandru Savu, Miko Fraikin, Valentin Huth, Bjarne Lass

## How we work

All code runs in Google Colab. The repo is only for syncing and for keeping
the notebooks and data in one place. Nothing needs to be installed locally.

- Open a notebook in Colab via File > Open notebook > GitHub.
- Save changes back via File > Save a copy in GitHub.
- Raw data in `data/raw/` is never changed. Cleaned data goes to
  `data/processed/`.
- Colab sessions are temporary. If a notebook creates a file we need later,
  download it and add it to the repo.

## Structure

```
notebooks/        one notebook per step or model, numbered
data/raw/         downloads from the APIs, unchanged
data/processed/   cleaned dataset
results/          predictions per model, metrics, figures
docs/             project plan, weekly log and other documents
```

What each of us did and plans to do is in `docs/weekly.md`, updated at the
Monday meeting.

## Notebooks

| Notebook                     | Owner    | Status                             |
| ---------------------------- | -------- | ---------------------------------- |
| `01_fetch_and_explore_raw`   | Bjarne   | done                               |
| `02_cleaning`                | Miko     | in progress, EE prices done        |
| `03_baseline_and_evaluation` | Miko     | open                               |
| `04_features`                | Valentin | open                               |
| `05_ridge_lasso`             | Valentin | open                               |
| `06_random_forest`           | Alex     | planning                           |
| `07_gradient_boosting`       | Alex     | planning                           |
| `08_knn`                     | Bjarne   | planning                           |
| `09_neural_network`          | Bjarne   | planning                           |

## Data

All sources are free and need no API key. Files in `data/raw/` are saved
unchanged, timestamps in UTC.

| File | Content |
| --- | --- |
| `elering_prices_ee/fi/lv/lt.csv` | day-ahead prices, one file per country |
| `elering_system_real.csv`, `elering_system_plan.csv` | consumption and production, measured and planned |
| `weather_forecast.csv`, `weather_previous_runs.csv`, `weather_actual.csv` | Open-Meteo weather at six locations |
| `holidays_ee.csv` | Estonian public holidays (Python `holidays` package) |

What we saw in the raw files is at the end of notebook 01.

## Ground rules for the forecast

A feature may only use information that is known at 12:00 CET on the day
before the forecast day. Otherwise the model sees the future. We keep
2026-01-01 to 2026-08-31 as a test period and use it once at the end.
