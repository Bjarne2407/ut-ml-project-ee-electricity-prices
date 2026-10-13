# Forecasting Estonian electricity prices

Team project for Machine Learning (MTAT.03.227) at the University of Tartu,
autumn 2026.

We try to predict the hourly day-ahead electricity price in Estonia for the
next three days and compare a few models against a simple baseline.

Team: Alexandru Savu, Miko Fraikin, Valentin Huth, Bjarne Lass

## How we work

All code runs in Google Colab. The repo is only for syncing and for keeping
the notebooks and data in one place. Nothing needs to be installed locally.

- Open a notebook in Colab via File > Open notebook
- - Save changes back via File > Save a copy in GitHub.
- Raw data goes to `data/raw/. Cleaned data goes to `data/processed/`.
- Colab sessions are temporary. If a notebook creates a file we need later,
  download it and add it to the repo.

### Access to the private repo from Colab

Each of us makes a fine-grained GitHub token with read access to this repo
only and stores it in Colab under Secrets as `GITHUB_TOKEN`. The first cell of
every notebook clones the repo with it. Never paste the token into a notebook
or into chat.

## Structure

```
notebooks/        one notebook per step or model, numbered
data/raw/         downloads from the APIs, unchanged
data/processed/   cleaned dataset
results/          predictions per model, metrics, figures
docs/             project plan and other documents
```

## Notebooks

| Notebook                     | Owner  | Status |
| ---------------------------- | ------ | ------ |
| `01_fetch_and_explore_raw`   | Bjarne | open   |
| `02_clean`                   | [name] | open   |
| `03_baseline_and_evaluation` | [name] | open   |

Model notebooks get added when we start them.

## Data

All sources are free and need no API key.

- Elering: day-ahead prices and system data (consumption, production)
- Open-Meteo: weather forecasts and actual weather
- Estonian public holidays (Python `holidays` package)

## Ground rules for the forecast

A feature may only use information that is known at 12:00 CET on the day
before the forecast day. Otherwise the model sees the future. We keep
2026-01-01 to 2026-08-31 as a test period and use it once at the end.
