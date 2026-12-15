# Forecasting Estonian electricity prices

Team project for Machine Learning (MTAT.03.227) at the University of Tartu,
autumn 2026.

Team: Alexandru Savu, Miko Fraikin, Valentin Huth, Bjarne Lass

At 12:00 CET the day-ahead auction for tomorrow closes. At that moment we
predict the 72 hourly prices in Estonia for the next three days and compare
five model types against a naive baseline. Day 1 is published about an hour
later, days 2 and 3 are where a forecast is useful.

## Results

Test on 2026: 278 forecasts with target days from 1 January to
11 October 2026, run once at the end. MAE in €/MWh, lower is better.

| Model             | Setup                    | Day 1 | Day 2 | Day 3 | Mean  | vs. baseline | Validation |
| ----------------- | ------------------------ | ----- | ----- | ----- | ----- | ------------ | ---------- |
| Gradient boosting | lr 0.05, 7 leaves        | 32.56 | 38.13 | 38.97 | 36.55 | −29 %        | 35.98      |
| Lasso             | alpha 3                  | 34.34 | 38.77 | 40.56 | 37.89 | −26 %        | 35.67      |
| MLP               | 128 units, dropout 0.2   | 34.49 | 40.58 | 41.92 | 39.00 | −24 %        | 40.14      |
| Ridge             | alpha 700                | 35.30 | 40.28 | 42.17 | 39.25 | −24 %        | 35.31      |
| Random forest     | max features 1.0, leaf 5 | 36.99 | 42.60 | 44.12 | 41.24 | −20 %        | 40.79      |
| kNN               | distance-weighted, k=10  | 37.57 | 43.43 | 44.25 | 41.75 | −19 %        | 37.84      |
| Baseline          | repeat last known day    | 44.84 | 53.40 | 55.72 | 51.32 |              |            |

All models use feature set 9. Validation is the mean MAE over the three
folds. Every model beats the baseline on all three days, and the gap grows
from day 1 to day 3.

Each setup was chosen on the validation mean before the test run. One
exception: for the MLP we took the best variant on fold 2025 (38.60), because
2026 is closer to 2025 than to the earlier years. On the three-fold mean a
smaller network (64 units, 38.96) was better.

Raw numbers: `results/test/`. Every variant we tried on validation:
`results/`.

## How we evaluate

- **No look-ahead.** A feature may only use information known at 12:00 CET
  on the day before the first forecast day.
- **Validation.** Three folds on 2021–2025. Each fold validates one year
  (2023, 2024, 2025) and trains on the years before it. Rows whose targets
  cross the year boundary are left out. All models use the same folds, rows
  and MAE function from `04_baseline_and_evaluation`.
- **Test.** Train on 2021–2025, test once on 2026.
- **Baseline.** The 24 prices of the last known day, repeated for all three
  days.

## Feature sets

One row per day d, the last day whose prices are known at 12:00. Targets are
the 72 hourly prices of d+1 to d+3.

| Set  | Content                                                                                   |
| ---- | ----------------------------------------------------------------------------------------- |
| 1    | 24 Estonian prices of day d, weekday and holiday flags                                    |
| 2    | 1 + the same 24 prices for Finland, Latvia and Lithuania                                  |
| 3    | 2 + Open-Meteo weather forecasts. Only from March 2024, too few rows, not used further    |
| 4    | 2 + Elering grid plan for day d (consumption, production, renewables, solar, balance)     |
| 5    | 2 + GFS weather forecasts for d+1 to d+3, daily means at six locations                    |
| 6    | 4 + GFS weather forecasts                                                                 |
| 7_xx | 6 reduced by lasso to xx features. Dropped: the selection saw two validation years        |
| 8    | 4 + Estonian price history of the last week (daily mean, min, max, weekly mean and std)   |
| 9    | 8 + aggregated weather (wind at Pärnu and Vaasa, Estonian mean wind, temperature, sun)    |

Grid plan and weather forecasts are published before 12:00 on day d. For
weather we use the GFS run of 00 UTC on day d.

## Notebooks

| Notebook                     | Owner    | What it does                                              |
| ---------------------------- | -------- | --------------------------------------------------------- |
| `01_fetch_and_explore_raw`   | Bjarne   | download prices, grid data, weather, holidays; first look |
| `01b_fetch_gfs_weather`      | Miko     | download archived GFS forecasts 2021–2026                 |
| `02_cleaning`                | Miko     | hourly series in UTC, duplicates and gaps                 |
| `02a_clean_gfs_weather`      | Miko     | wind speeds and quality flags for GFS                     |
| `02b_normalize_24h`          | Miko     | every day to 24 hours (clock-change days)                 |
| `03_feature_sets`            | Valentin | feature sets 1–9                                          |
| `04_baseline_and_evaluation` | Miko     | baseline, folds and the shared `evaluate` function        |
| `05_ridge_lasso`             | Valentin | ridge and lasso, lasso feature selection (set 7)          |
| `06_random_forest`           | Alex     | random forest                                             |
| `07_gradient_boosting`       | Alex     | gradient boosting                                         |
| `08_knn`                     | Bjarne   | k-nearest neighbours                                      |
| `09_neural_network`          | Bjarne   | MLP in Keras                                              |

Notebooks 01b, 02a and 02b document the weather pipeline in detail.

## Data

All sources are free and need no API key. `data/raw/` holds the downloads
unchanged, `data/processed/` the cleaned files.

| Source                                                                          | Content                                                    |
| ------------------------------------------------------------------------------- | ---------------------------------------------------------- |
| Elering                                                                         | day-ahead prices for EE, FI, LV, LT; grid plan and actuals |
| NOAA GFS via [dynamical.org](https://dynamical.org/catalog/noaa-gfs-forecast/) | weather forecasts at six locations, CC BY 4.0              |
| Open-Meteo                                                                      | weather forecasts (set 3 only)                             |
| `holidays` package                                                              | Estonian public holidays                                   |

Since 1 October 2025 prices are published every 15 minutes. We average them
to hourly values.

## Running it

Everything runs in Google Colab, nothing needs to be installed locally. Open
a notebook via File > Open notebook > GitHub and run it top to bottom. The
setup cells clone the repo with a Colab secret `GITHUB_TOKEN`, from when the
repo was private. Add any GitHub token as that secret, or replace the clone
with a plain
`git clone https://github.com/Bjarne2407/ut-ml-project-ee-electricity-prices.git`.

## Limitations

- One test period of nine months, no significance test. Gradient boosting
  and lasso are 1.3 €/MWh apart.
- The best feature set differed between models, and more features did not
  always help.
- We did not get to combining models or to the research questions on
  savings.

## Docs

- `docs/project-plan.md`: the original plan from October
- `docs/weekly.md`: weekly log with all decisions
- `docs/intermediate-presentation.md`, `docs/final-presentation.md`: speaker notes
- `docs/T15 - Forecasting Estonian electricity prices - intermediate.pdf`,
  `docs/T15 - Forecasting Estonian electricity prices - final.pdf`: slides
