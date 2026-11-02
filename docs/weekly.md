# Weekly log

We meet every Monday, each meeting closes one week and opens the next:

1. Everyone fills in **Done** for the week that ends today.
2. We agree on **Planned** for the week that starts tomorrow and add a new
   section on top.
3. Decisions and blockers go under the week where they came up.

Original plan: [project-plan.md](project-plan.md). Newest week first.

## Nov 3 – Nov 9

Milestone of 08.11 from the plan: first versions of all models and a first
comparison. Intermediate presentation on Tue 17.11.

| Member   | Planned                                                                                                      | Done |
| -------- | ------------------------------------------------------------------------------------------------------------ | ---- |
| Alex     | push `06_random_forest` and `07_gradient_boosting`, validation MAE per day, first look at feature importance |      |
| Bjarne   | first neural network (`09_neural_network`) on feature set 1 and first look on feature importance             |      |
| Miko     | naive baseline and evaluation function with fixed validation folds (`03_baseline_and_evaluation`)            |      |
| Valentin | build a second feature set and run ridge/lasso (`05_ridge_lasso`)                                            |      |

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
