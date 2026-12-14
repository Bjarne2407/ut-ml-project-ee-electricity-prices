# Weekly log

We meet every Monday, each meeting closes one week and opens the next:

1. Everyone fills in **Done** for the week that ends today.
2. We agree on **Planned** for the week that starts tomorrow and add a new
   section on top.
3. Decisions and blockers go under the week where they came up.

Original plan: [project-plan.md](project-plan.md). Newest week first.

## Dec 9 – Dec 15

Status on Sun 13.12. Final presentation on Tue 15.12.

What happened:

- 11.12, Valentin: sets 4–6 regenerated, weekday is now one-hot for day d
  only (`weekday_d_mon` … `weekday_d_sun`), `weekday_d1..d3` are gone. New
  sets 7_61, 7_107, 7_148, 7_177 (set 6 reduced by lasso, the number is the
  feature count), 8 and 9. Ridge/lasso on all of them.
- 12.12, Bjarne: kNN and MLP on sets 7_xx, 8 and 9. The notebooks now take
  the baseline from set 1, because the 7_xx sets lack some `p_d_hXX`
  columns. The kNN and MLP results on sets 4–6 from 08.12 stay: the old
  files differ only in the weekday encoding, all other values are identical.

Decisions (13.12):

- One test setup per model, chosen on the mean over the three folds
  (MLP: on fold 2025, see below):

| Model             | Setup                       | Feature set | Validation MAE (3 folds)                    |
| ----------------- | --------------------------- | ----------- | ------------------------------------------- |
| Ridge             | alpha=700                   | 9           | 35.31                                       |
| Lasso             | alpha=3                     | 9           | 35.67                                       |
| Random forest     | max features 1.0, leaf 5    | 9           | 40.79                                       |
| Gradient boosting | lr 0.05, 7 leaves           | 9           | 35.98                                       |
| kNN               | distance, k=10              | 9           | 37.84                                       |
| MLP               | 128 units, dropout 0.2      | 9           | 40.14 (fold 2025: 38.60)                    |

The MLP uses set 9. It has the best result on fold 2025 (38.60, set 6:
39.61), and 2026 is closer to 2025 than to the earlier years. The 7_xx
sets are out because their features were selected on 2021–2024, which
includes the validation years of folds 2023 and 2024.

| Member   | Planned                                                                                   | Done |
| -------- | ----------------------------------------------------------------------------------------- | ---- |
| Valentin | test run ridge/lasso; README row                                                          | Done |
| Alex     | RF and GB on sets 7_xx, 8, 9 (baseline from set 1); choose setups; test runs; README rows | Done |
| Bjarne   | test runs kNN (set 9) and MLP (set 9)                                                     | Done |

Timeline:

| Date              | What                               |
| ----------------- | ---------------------------------- |
| Sun 13.12         | test runs kNN and MLP              |
| Mon 14.12 morning | remaining test runs, final results |
| Mon 14.12         | slides                             |
| Tue 15.12 morning | final run-through                  |
| Tue 15.12         | final presentation                 |
| Sun 20.12         | team evaluation questionnaire      |

## Dec 2 – Dec 8

Meeting on Wed 02.12. Final presentation on Tue 15.12, so two weeks left.
Proposal for the plan, to agree at the meeting.

| Member   | Planned                                                                           | Done                                                                                                  |
| -------- | --------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| Miko     | weather forecasts for 2021–2026 (requirements below); shared test-run function    | GFS forecasts 2021–2026 collected, cleaned and normalized (03.12). Test-run function dropped on 13.12 |
| Valentin | set 4 = 2 + grid data; set 5 = 2 + new weather data; set 6 = 4 + new weather data | Done                                                                                                  |
| Alex     | improve RF and GB, polish notebooks, run them on the new sets                     | RF and GB on sets 1, 2, 4, 5, 6 (09.12)                                                               |
| Bjarne   | improve kNN and MLP, polish notebooks, run them on the new sets                   | kNN and MLP on sets 4, 5, 6 (08.12)                                                                   |

Timeline:

| Date              | What                                                                   |
| ----------------- | ---------------------------------------------------------------------- |
| Wed 02.12         | meeting                                                                |
| 02.12 – 08.12     | weather data, test-run function, new feature sets, model work          |
| Wed 09.12         | meeting: freeze models, plan the slides                                |
| 09.12 – 14.12     | test run on 2026 with Miko's function (Valentin, Alex, Bjarne), slides |
| Tue 15.12 morning | final run-through                                                      |
| Tue 15.12         | final presentation                                                     |

Weather data needs to be:

- forecasts, not measured weather, covering at least 2022 to the end of our
  test period (11.10.2026), so all validation years and the test run work
- public and free
- issued before 12:00 CET on D-1 (no leakage), one source for the whole period

One option: GFS forecast archive at dynamical.org
(<https://dynamical.org/catalog/noaa-gfs-forecast/>), from May 2021 until
today, use the 00 UTC run of D-1.

To decide on 02.12:

- what we drop for 15.12: stacking, research questions 2 and 3
- fallback if the weather data is not ready by 06.12

## Nov 11 – Nov 17

Meeting on Wed 11.11, 11:00–11:45. Intermediate presentation on Tue 17.11.
Main focus this week: the slides.

| Member   | Planned                                                                                                                                        | Done |
| -------- | ---------------------------------------------------------------------------------------------------------------------------------------------- | ---- |
| Alex     | rename `06_random_forest .ipynb` to `06_random_forest.ipynb`; slides for his part; start improving RF and GB and running them on feature set 2 |      |
| Bjarne   | slides for his part; start improving kNN and MLP and running them on feature set 2                                                             |      |
| Miko     | slides for his part; look for more data, above all a longer history of weather forecasts                                                       |      |
| Valentin | slides for his part; feature set 3 with weather data                                                                                           |      |

Results so far, feature set 1, validation year 2025 (trained on 2021–2024).
MAE in €/MWh per forecast day, lower is better. For us, not for the
intermediate slides.

| Model                        | Notebook               | Day 1 | Day 2 | Day 3 | Mean |
| ---------------------------- | ---------------------- | ----- | ----- | ----- | ---- |
| Naive baseline               | all                    | 45.0  | 52.7  | 56.3  | 51.3 |
| Ridge, alpha 100             | `05_ridge_lasso`       |       |       |       | 43.5 |
| kNN, distance-weighted, k=40 | `08_knn`               | 41.4  | 45.3  | 46.8  | 44.5 |
| Random forest, tuned         | `06_random_forest`     | 39.7  | 47.2  | 48.7  | 45.2 |
| Gradient boosting, tuned     | `07_gradient_boosting` | 36.2  | 44.0  | 46.5  | 42.2 |
| MLP 128-128                  | `09_neural_network`    | 36.3  | 44.2  | 46.9  | 42.5 |

Ridge only reports one MAE over all 72 hours, on a split with two extra
validation days, so it is not fully comparable yet. Alex's mean over three
folds (2023–2025): baseline 46.8, RF 41.2, GB 38.0. Once every model uses
the shared evaluation from `04_baseline_and_evaluation`, all numbers come
from the same three folds.

Decisions:

- **Intermediate presentation without result numbers.** We give an overview
  of the project and our work: first models trained on feature set 1, test
  data not touched yet. Next: run the models on new feature sets (neighbour
  prices, weather), improve them on the training data, then one final run on
  the test data. Numbers come in the final presentation.
- **Test set is used once, at the end**, after the models are improved.
- **Feature set 3 adds weather data.** Weather forecasts only start in
  2024–2025, so this set has fewer rows. We compare a smaller data set with
  more features against a larger one with fewer features.
- **Shared evaluation:** `04_baseline_and_evaluation` (Miko). Model notebooks
  copy its helper cells, as described in its section 7.
- Done since the last meeting: feature set 2 column names fixed and
  `09_ridge_lasso` renamed to `05_ridge_lasso` (Valentin), evaluation
  notebook `04_baseline_and_evaluation` (Miko).

## Nov 3 – Nov 9

Milestone of 08.11 from the plan: first versions of all models and a first
comparison. Intermediate presentation on Tue 17.11.

| Member   | Planned                                                                                                      | Done                                                                                                                           |
| -------- | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------ |
| Alex     | push `06_random_forest` and `07_gradient_boosting`, validation MAE per day, first look at feature importance | both pushed on feature set 1, tuned, permutation importance. Mean MAE over 3 folds: RF 41.2, GB 38.0, baseline 46.8            |
| Bjarne   | first neural network (`09_neural_network`) on feature set 1 and first look on feature importance             | first MLP on feature set 1, validation 2025: 36.3 / 44.2 / 46.9 (baseline 45.0 / 52.7 / 56.3). Feature importance not done yet |
| Miko     | naive baseline and evaluation function with fixed validation folds (`03_baseline_and_evaluation`)            |                                                                                                                                |
| Valentin | build a second feature set and run ridge/lasso (`05_ridge_lasso`)                                            | feature set 2 (set 1 + FI, LV, LT prices of day d); ridge/lasso on feature set 1, best ridge MAE 43.5                          |

Decisions:

- in next weeks weekly we will discuss our results and prepare for the intermediate presentation
- next weeks weekly on wednesday, 11.11.2026, from 11-11.45am

## Oct 27 – Nov 2

| Member   | Planned                                                                           | Done                                                                                                                             |
| -------- | --------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| Alex     | plan random forest and gradient boosting, ready to run on the feature set         | first versions of random forest and gradient boosting, built and run. Not in the repo yet                                        |
| Bjarne   | plan k-nearest neighbours and the neural network, ready to run on the feature set | first kNN on feature set 1 (`08_knn`)                                                                                            |
| Miko     | clean the remaining data sources                                                  | FI, LV, LT prices, system data, weather (3 sources) and holidays cleaned (`02_cleaning`)                                         |
| Valentin | first feature set                                                                 | feature set 1: last day's 24 prices, weekday and holiday flags, 72 targets (`03_feature_sets`, `feature-sets/features_set1.csv`) |

Decisions:

- Test period is 2026 up to the end of our data (currently 2026-10-11),
  not only January to August as in the plan. We have the data, so we use
  it. `features_set1.csv` already splits this way.

## Oct 20 – Oct 26

Planned from the project plan, milestone of 25.10: cleaned hourly dataset,
naive baseline, evaluation function, first feature set.

| Member   | Planned                                       | Done                                                                                                               |
| -------- | --------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| Alex     | nothing, models start Oct 27                  |                                                                                                                    |
| Bjarne   | nothing, models start Oct 27                  |                                                                                                                    |
| Miko     | cleaning, naive baseline, evaluation function | EE prices cleaned to an hourly UTC series from 2021 (`02_cleaning`, `data/processed/elering_prices_ee_hourly.csv`) |
| Valentin | nothing                                       |                                                                                                                    |

Decisions:

-
