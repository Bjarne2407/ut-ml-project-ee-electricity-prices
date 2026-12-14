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
| `01b_fetch_gfs_weather`      | Miko     | done: GFS forecasts 2021–2026, metadata and quality checks                 |
| `02_cleaning`                | Miko     | done: existing sources in `data/processed/`                               |
| `02a_clean_gfs_weather`      | Miko     | done: GFS wind speeds, source interval means and quality flags            |
| `02b_normalize_24h`          | —        | all ten hourly sources normalized, including GFS                         |
| `03_feature_sets`            | Valentin | done: feature sets 1-9                                                     |
| `04_baseline_and_evaluation` | Miko     | done: naive baseline, three validation folds, shared `evaluate` function   |
| `05_ridge_lasso`             | Valentin | done: feature sets 1, 2, 4–9; test run on set 9                            |
| `06_random_forest`           | Alex     | done: feature sets 1, 2, 4–9; test run on set 9                            |
| `07_gradient_boosting`       | Alex     | done: feature sets 1, 2, 4–9; test run on set 9                            |
| `08_knn`                     | Bjarne   | done: feature sets 1, 2, 4–9; test run on set 9                            |
| `09_neural_network`          | Bjarne   | done: feature sets 1, 2, 4–9; test run on set 9                            |

## Feature Sets

| Number | Content | Status |
| --- | --- | --- |
| 1 | Estonian prices of day d + weekday and holiday flags| Done |
| 2 | 1 + Finnish, Latvian and Lithuanian prices | Done |
| 3 | 2 + weather forecasts, only from 03/2024 | Done |
| 4 | 2 + Elering grid plan of day d (consumption, production, renewables, solar forecast, balance) | Done |
| 5 | 2 + updated weather data | Done |
| 6 | 4 + updated weather data | Done |
| 7_xx | L1 regularised feature sets, xx stands for the amount of features | Done |
| 8 | 4 + statistics of the last week estonian prices (min, max, mean, std per day and week) | Done |
| 9 | 8 + aggregated wheather data | Done |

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
- **Test run rules.** Every notebook runs its own test in a last cell (copy
  it from `08_knn`), there is no shared test function:
  - choose one setup per model on validation (mean over the three folds)
    before touching the test, then run it once
  - train on all train rows (2021–2025)
  - score only on the 278 test days that exist in every feature set
    (31.12.2025 – 08.10.2026, sets 5, 6, 7 and 9 end earlier than the rest)
  - the baseline on these days must come out at 51.32
  - save `results/test/<notebook>_set<N>.csv` with the rows baseline and
    the model, same columns as the validation files, `fold` = `test`

## Data

All sources are free and need no API key. Files in `data/raw/` are saved
unchanged, timestamps in UTC.

| File                                                                      | Content                                              |
| ------------------------------------------------------------------------- | ---------------------------------------------------- |
| `elering_prices_ee/fi/lv/lt.csv`                                          | day-ahead prices, one file per country               |
| `elering_system_real.csv`, `elering_system_plan.csv`                      | consumption and production, measured and planned     |
| `weather_forecast.csv`, `weather_previous_runs.csv`, `weather_actual.csv` | Open-Meteo weather at six locations                  |
| `weather_gfs/weather_gfs_<year>.csv` | Archived GFS forecasts for the same six locations, grouped by forecast year |
| `holidays_ee.csv`                                                         | Estonian public holidays (Python `holidays` package) |

What we saw in the raw files is at the end of notebook 01.

### New GFS weather forecasts

Run `01b_fetch_gfs_weather` in a Python 3.12+ Colab runtime from the project
root (or from `notebooks/`). Its setup cell installs the extra archive-access
package. The source is [NOAA GFS from dynamical.org](https://dynamical.org/catalog/noaa-gfs-forecast/),
licensed under CC BY 4.0, with no API key or purchase required. Existing
Open-Meteo files remain available for the later comparison.

Each forecast uses the 00 UTC run of the previous day and contains only the
three predicted `Europe/Berlin` market days. That is normally 72 real hours,
or 71/73 across a clock change; 24-hour normalization comes later. Complete
windows start on 2021-05-02 through 2026-10-09, so their target hours end on
2026-10-11. `forecast_date` means the first predicted day, while the existing
feature-set row date means the previous day.

The yearly CSVs in `data/raw/weather_gfs/` contain `forecast_date`, `location`,
`init_time_utc`, `time_utc`, `lead_time_hours`, and seven unchanged source
fields: temperature, four wind components, cloud cover and shortwave radiation.
The unique key is `forecast_date, location, time_utc`; target timestamps overlap
between forecasts and must not be deduplicated on their own.
Wind is in m/s. Radiation and cloud cover retain their original averaging
intervals; hourly timestamps do not imply individual hourly means. Conversion
to wind speeds, cleaning and feature sets are separate steps.

`weather_gfs_runs.csv` records the selected run and any fallback. If required
values are missing, the notebook tries earlier GFS runs up to 24 hours before
the standard run, always using one common run for all locations and fields.
Unresolved gaps remain missing and are reported. The normal publication
schedule is assumed to make the 00 UTC run available before the forecast
cutoff; the data does not provide historical publication timestamps.

`weather_gfs_metadata.json` records the archive snapshot, configuration,
versions, source attributes, selected grid points and file checksums.
`weather_gfs_quality.csv` reports missing values and ranges by year, location
and variable. A completed download may still contain explicitly reported
source gaps. Rerunning skips only verified complete yearly exports with a
matching snapshot and configuration. In Colab, download the output folder
before ending the session and add it to the repo.

The current export contains 1,987 three-day forecasts and 858,384 rows. There
are no unresolved missing values. For forecast date 2022-12-01, the selected
fallback is the 2022-11-29 12 UTC run, replacing the incomplete 2022-11-30
00 UTC run.

### Cleaned GFS data and the next normalization step

The processing order is `02_cleaning` → `02a_clean_gfs_weather` →
`02b_normalize_24h`. Notebook 02a reads the local files from 01b and needs only
pandas and NumPy; it can also run independently of notebook 02 once those raw
GFS files exist. It verifies all source checksums and the run register before
processing, then saves yearly clean/quality pairs to `data/processed/weather_gfs/`.

The clean table has three separate column groups:

| Group | Columns |
| --- | --- |
| Provenance | `forecast_date`, `location`, `init_time_utc`, `time_utc`, `lead_time_hours` |
| Measurements | `temperature_2m`, `wind_speed_10m`, `wind_speed_100m`, `cloud_cover_interval_mean`, `shortwave_radiation_interval_mean` |
| Interval metadata | `source_interval_hours` |

Temperature stays in °C. Both wind speeds use `hypot(u, v) * 3.6`, giving km/h
as in the existing weather data; negative components are valid directions.
Cloud cover (%) and radiation (W/m²) remain unchanged source interval means.
Their interval ends at `time_utc` and starts `source_interval_hours` earlier,
where `source_interval_hours = ((lead_time_hours - 1) % 6) + 1`. An interval can
start before the stored forecast window. These values are not reconstructed
hourly means.

The matching quality table has the same provenance fields, `<variable>_missing`
and `<variable>_suspect` for each measurement, plus `fallback_run` and
`fallback_hours`. Cloud cover outside 0–100% and negative radiation are flagged
and retained. Missing measurements remain missing; structural errors block
the export. No fitted temperature or wind outlier thresholds are used.

`summary.csv`, `coverage.csv`, `reviews.csv` and `year_summary.csv` report the
checks. `manifest.json` separates measurement, provenance and interval columns
and records input/output checksums, units and transformation rules. All years
are staged and checked before publication; the manifest is written last.
An export is valid only when `complete` is true **and all listed output
checksums match**, since replacing multiple files is not jointly atomic.

The current cleaned export retains all 858,384 rows and 1,987 forecasts, with
no missing or suspect measurements and one documented fallback forecast.
Raw data remain unchanged. Notebook 02a does not normalize local days: the
original 71/73-hour windows remain intact.

### Normalized 24-hour profiles

Run the simplified `02b_normalize_24h` after 02 and 02a. It processes the four
price series, two Elering system sources, three older weather sources and GFS.
It uses `Europe/Berlin` as the existing project-day convention, shared with
notebook 03 and the saved GFS windows; it does not switch individual sources to
Tallinn time. Holiday date lists are not normalized.

Ordinary days are unchanged. At the spring clock change, the missing local
hour is the mean of both neighbours. At the autumn change, both occurrences of
the repeated hour are averaged. Both values are required per measurement;
other gaps remain missing. Expected hours come from the timezone calendar, so
an ordinary day with a missing source hour is not mistaken for a DST day.
Partial first/last days are excluded independently per source/location and counted.

Files go to `data/processed/normalized_24h/`. Existing sources retain the profile
name `<source>_24h.csv`; GFS is split into `weather_gfs_<year>_24h.csv`. Each has
a matching `_24h_quality.csv` containing the same row keys and one `operation`
column: `unchanged`, `dst_interpolated` or `dst_averaged`. Operations describe
the applied rule even when the resulting value remains missing. Detailed
original quality information stays in the cleaned input files; no nested JSON
reports are generated.

Profiles use `date, hour` and, for weather, `location`. GFS additionally keeps
`forecast_date` and its constant `init_time_utc`. It is normalized separately
per forecast date/location, only for the five declared weather measurements;
each group produces three days of 24 positions. Lead times and interval lengths
are not averaged. Cloud cover and radiation retain their `_interval_mean` names
and do not become reconstructed hourly means or energy quantities.

All files are staged, checked and read back before publication. Use a completed
run; file replacement is not jointly atomic if interrupted. Raw and cleaned
inputs stay unchanged. Notebook 03 still needs to consume these profiles; the
operation flags identify synthetic price labels for later evaluation.

The current 02b run produces 1,918,176 profile rows across all ten sources.
GFS contributes 858,384 rows (1,987 forecasts × six locations × 72 positions),
with no missing weather values. Existing gaps in system data and older weather
forecasts remain missing.

## Ground rules for the forecast

A feature may only use information that is known at 12:00 CET on the day
before the forecast day. Otherwise the model sees the future. We keep
2026 (from 2026-01-01 to the end of the data, currently 2026-10-11) as a
test period and use it once at the end.
