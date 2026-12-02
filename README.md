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
feature-sets/     model input tables, one CSV per feature set
results/          validation MAE per notebook and feature set, test/ at the end
docs/             project plan, weekly log and other documents
```

What each of us did and plans to do is in `docs/weekly.md`, updated at the
Monday meeting.

## Notebooks

| Notebook                     | Owner    | Status                                                                     |
| ---------------------------- | -------- | -------------------------------------------------------------------------- |
| `01_fetch_and_explore_raw`   | Bjarne   | done                                                                       |
| `02_cleaning`                | Miko     | done, all sources in `data/processed/`                                     |
| `03_feature_sets`            | Valentin | feature sets 1-4 done  |
| `04_baseline_and_evaluation` | Miko     | done: naive baseline, three validation folds, shared `evaluate` function   |
| `05_ridge_lasso`             | Valentin | first version on feature set 1                                             |
| `06_random_forest`           | Alex     | first version on feature set 1, tuned                                      |
| `07_gradient_boosting`       | Alex     | first version on feature set 1, tuned                                      |
| `08_knn`                     | Bjarne   | first version on feature set 1                                             |
| `09_neural_network`          | Bjarne   | first version on feature set 1                                             |

## Feature Sets

| Number | Content | Status |
| --- | --- | --- |
| 1 | Estonian prices of day d + weekday and holiday flags| Done |
| 2 | 1 + Finnish, Latvian and Lithuanian prices | Done |
| 3 | 2 + weather forecasts, only from 03/2024 | Done |
| 4 | 2 + Elering grid plan of day d (consumption, production, renewables, solar forecast, balance) | Done |
| 5 | 2 + updated weather data | in planning |
| 6 | 4 + updated weather data | in planning |

## Saving results

Every model is evaluated with the shared `evaluate` function from
`04_baseline_and_evaluation`. Copy its helper cells into your notebook as
described in its section 7. That way every result comes from the same three
validation folds (2023, 2024, 2025) and the same rows.

- **One CSV per notebook and feature set** in `results/`, named
  `<notebook>_set<N>.csv`, e.g. `results/09_neural_network_set2.csv`.
- **Columns:** `model, feature_set, fold, d1, d2, d3, mean`, which is the
  output of `evaluate` plus the feature set. One row per model variant and
  fold, so every variant you tried is in the file, not only the best one.
- At the end of the notebook:

  ```python
  results = pd.concat([baseline_results, mlp_results, dropout_results])
  results.insert(1, "feature_set", 2)
  results.to_csv("results/09_neural_network_set2.csv", index=False)
  ```

  Then download the file and upload it to `results/` on GitHub, like any
  other file a Colab notebook creates.
- Rerunning a notebook overwrites its file. Never edit a results file by
  hand. The numbers in `docs/weekly.md` and on the slides come from these
  files.
- **Test results are separate.** The single final run on the 2026 test data
  goes to `results/test/`. Until then, nothing in `results/` touches 2026.

## Data

All sources are free and need no API key. Files in `data/raw/` are saved
unchanged, timestamps in UTC.

| File                                                                      | Content                                              |
| ------------------------------------------------------------------------- | ---------------------------------------------------- |
| `elering_prices_ee/fi/lv/lt.csv`                                          | day-ahead prices, one file per country               |
| `elering_system_real.csv`, `elering_system_plan.csv`                      | consumption and production, measured and planned     |
| `weather_forecast.csv`, `weather_previous_runs.csv`, `weather_actual.csv` | Open-Meteo weather at six locations                  |
| `holidays_ee.csv`                                                         | Estonian public holidays (Python `holidays` package) |

What we saw in the raw files is at the end of notebook 01.

## Ground rules for the forecast

A feature may only use information that is known at 12:00 CET on the day
before the forecast day. Otherwise the model sees the future. We keep
2026 (from 2026-01-01 to the end of the data, currently 2026-10-11) as a
test period and use it once at the end.
