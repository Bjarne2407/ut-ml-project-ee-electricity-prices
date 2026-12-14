# Forecasting Estonian electricity prices three days ahead

Final presentation, Tue 15.12, Tuesday slot.

**Team:** Alexandru Savu, Miko Fraikin, Valentin Huth, Bjarne Lass.

## Plan

5 minutes, hard limit, offline, all four of us present. Slides in Google
Slides, uploaded to the Tuesday Drive folder. Slides are made without AI.

Graded on work complexity 40 %, presentation quality 30 %, task completion
25 %, time 5 %.

Required content: team intro, problem and why it is worth solving, approach,
methods, results, whether the results matched our expectations, lessons
learned, repository link.

| Part | Who      | Topic                                    | Time | Cumulative |
| ---- | -------- | ---------------------------------------- | ---- | ---------- |
| 1    | Bjarne   | Team, problem and why, task setup        | 1:10 | 1:10       |
| 2    | Valentin | Approach and methods                     | 1:10 | 2:20       |
| 3    | Alex     | Results on 2026                          | 1:10 | 3:30       |
| 4    | Miko     | Expectations, lessons, limitations, repo | 1:00 | 4:30       |

30 seconds buffer

Timeline:

- Mon 14.12: missing test runs in `results/test/`, then everyone builds the
  slides for their part
- Tue 15.12, before our slot: run-through together with a stopwatch, then
  upload to the Tuesday folder

## Results so far

Test period: the 278 days that exist in every feature set. MAE in €/MWh.

| Model             | Setup                  | Set | Day 1 | Day 2 | Day 3 | Mean  | File                                      |
| ----------------- | ---------------------- | --- | ----- | ----- | ----- | ----- | ----------------------------------------- |
| Baseline          | repeat last known day  |     | 44.84 | 53.40 | 55.72 | 51.32 | every test file                           |
| kNN               | distance, k=10         | 9   | 37.57 | 43.43 | 44.25 | 41.75 | `results/test/08_knn_set9.csv`            |
| MLP               | 128 units, dropout 0.2 | 9   | 34.49 | 40.58 | 41.92 | 39.00 | `results/test/09_neural_network_set9.csv` |
| Ridge             | alpha 700              | 9   | 35.30 | 40.28 | 42.17 | 39.25 | `results/test/05_ridge_set9.csv`          |
| Lasso             | alpha 3                | 9   | 34.34 | 38.77 | 40.56 | 37.89 | `results/test/05_lasso_set9.csv`          |
| Random forest     | max features 1.0, leaf 5 | 9 | 36.99 | 42.60 | 44.12 | 41.24 | `results/test/06_random_forest_set9.csv` |
| Gradient boosting | lr 0.05, 7 leaves      | 9   | 32.56 | 38.13 | 38.97 | 36.55 | `results/test/07_gradient_boosting_set9.csv` |

---

# Part 1: Bjarne (1:10)

Team intro, problem and why it is worth solving, task setup (forecast at
12:00, 72 hourly prices, naive baseline and the goal to beat it), the five
models and who built which. Mostly as in the intermediate presentation,
shorter.

## Title (0:10)

- "Hi, we're Alex, Miko, Valentin and Bjarne."
- "We've been working on forecasting Estonian electricity prices three days
  ahead."

## Problem and task setup (0:40)

- "Every day at 12:00 the electricity auction for the next
  day closes. That's when we make our forecast."
- "We predict the next three days, 24 hourly prices each,
  so 72 prices in euros per megawatt hour."
- "Day 1 gets published an hour later, but days 2 and 3 nobody knows yet, so
  that's where a forecast really helps."
- "Our baseline just repeats the last known day for all three days. Every
  model has to beat that."

## Our team (0:20)

- "We wanted to compare different models, so we split the work by model."
- Go along the pipeline: "Miko cleaned the data and built the baseline and
  evaluation, Valentin did the feature sets and ridge and lasso, Alex random
  forest and gradient boosting, and I did kNN and the neural network."
- Lead into part 2: "Valentin now shows you how we built the features and
  tested the models."

If asked:

- **Why does it matter?** Prices change a lot from hour to hour, so knowing
  them early helps to plan when to use electricity.
- **How did you work together?** Everyone owned their part, but we helped
  each other and decided the important things together in a weekly meeting.
- **Why 12:00?** That's when the day-ahead auction closes. Anything later
  would be cheating, day 1 is already known by then.
- **Why such a simple baseline?**

---

# Part 2: Valentin (1:10)

Approach and methods: data in short, the feature sets and how they grew,
validation on three folds and the test run on 2026. The models and the
baseline are already introduced in part 1.

## Slide 1: Feature sets (0:50)
 - "All our data is public: day-ahead prices for Estonia and its neighbours, Elering's grid plan, weather forecasts and holidays."
 - "One rule for every feature: it may only use what's known at 12:00 the day before."
 - Point at the table: "Each set builds on an earlier one. Set 1 has the 24 prices of the last known day, plus weekday and holiday flags."
 - "Adding Finland, Latvia and Lithuania already helped, because the markets are coupled. The grid plan in set 4 helped clearly."
 - "The price history of the last week in set 8 barely changed anything on average."
 - "Weather was our blocker last time. With a longer forecast archive we could add it back to 2021. Raw forecasts on top of the grid data didn't help, but aggregated into a few regional values in set 9 they did. That took ridge from about 36.6 to 35.3."
 - [CUT FIRST, 0:12] "We also tried lasso as a feature selector. Set 7 keeps only the features lasso picked from set 6. It looked good, but the selection had seen our validation years, so those scores were too optimistic and we left it out."
 - "So all models use set 9."

## Slide 2: Validation and test (0:20)
 - Point at 2023–2025: "To compare fairly, we validate on three folds. Each year from 2023 to 2025 is predicted by a model trained only on the years before it."
 - "Every model picks one setup on the average over these three folds."
 - Point at 2026: "Only then do we train on 2021 to 2025 and test once on 2026."
 - Lead into part 3: "Alex now shows you how that went."

If asked:

 - **Why not the lasso sets?** The selection was fitted on 2021–2024, which includes the validation years of folds 2023 and 2024. The clean way would be to select inside each fold. The lasso model on set 9 does that anyway.
 - **What happened to set 3?** Its weather forecasts only went back to March 2024, so too few rows. The GFS archive replaced it.
 - **How is the weather leak-free?** We only use forecast runs issued before 12:00 on the day before. (Confirm the exact run with Miko.)
 - **Did more features always help?** No. Set 8 barely beat set 4, and raw weather on top of the grid data made ridge worse.
 - **Why such a large alpha (700)?** Many strongly correlated features, for example 24 hourly prices for four countries.
 - **Why is 2026 not a full year?** The test period is 31.12.2025 to 08.10.2026, the 278 days that exist in every feature set

---

# Part 3: Alex (1:10)

Results on 2026: one visualisation comparing all models against the
baseline.

-

If asked:

-

---

# Part 4: Miko (1:00)

Whether the results matched our expectations, lessons learned,
limitations, repository link.

Key points (team to agree):

- Lessons: more features didn't automatically help, and the best feature
  set depends on the model, so next time focus on one model type earlier.
- Limitations: everything took way more time than planned, so no combined
  model and no research questions 2 and 3.
- Repository link

If asked:

-
