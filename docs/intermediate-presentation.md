<!--
Plan (agreed 11.11, not shown on slides)

Tue 17.11, Dima's Tuesday slot. 5 minutes, all four of us present and answer
questions together.

https://docs.google.com/presentation/d/1SlHFqIgRuQ_UNTZOC2q_Js8oCAVRewI7gJZ1PsX9iYY/edit?usp=sharing

Four parts, one per person. Everyone decides how many slides their part
needs. The time per part is the limit:

| Part | Who      | Topic                                          | Time | Cumulative |
| ---- | -------- | ---------------------------------------------- | ---- | ---------- |
| 1    | Bjarne   | Team, who does what, problem and why           | 1:10 | 1:10       |
| 2    | Miko     | Data and setup                                 | 1:00 | 2:10       |
| 3    | Valentin | Progress so far, blockers                      | 1:00 | 3:10       |
| 4    | Alex     | Models so far, next steps                      | 1:10 | 4:20       |

40 seconds buffer. Each part ends with one sentence that leads into the next.

No result numbers. We show what the project is and what we have built:
first models trained on feature set 1, test data not touched yet. Next:
new feature sets (neighbour prices, weather), improve the models on the
training data, then one final run on the test data. Numbers come in the
final presentation.

Timeline:

- by Fri 13.11: Miko builds the design and the base slide deck
- Sat–Sun 14.–15.11: everyone adds the slides for their part
- Tue 17.11, before our slot: run-through together with a stopwatch, then
  upload to the Tuesday folder

Checklist:

- Write the slide content yourselves, no AI-generated slides.
- Real data, figures and tables where they help.
- Make sure everyone can explain all content and figures.
- Replace every placeholder and remove prompts before presenting.
-->

# Forecasting Estonian electricity prices three days ahead

Intermediate presentation · 17.11

**Team:** Alexandru Savu, Miko Fraikin, Valentin Huth, Bjarne Lass.

https://docs.google.com/presentation/d/1SlHFqIgRuQ_UNTZOC2q_Js8oCAVRewI7gJZ1PsX9iYY/edit?usp=sharing

<!-- Part 1 | Presenter: Bjarne | Time: 0:15 | Cumulative: 0:15
Points to cover:
- Own project, no project owner. Approved by Taavi (practice group 5) on 01.10.
-->

---

# Who does what

| Team member | Responsible for                                     |
| ----------- | --------------------------------------------------- |
| Alex        | random forest, gradient boosting                    |
| Bjarne      | data fetching, k-nearest neighbours, neural network |
| Miko        | data cleaning, baseline and evaluation              |
| Valentin    | feature sets, ridge and lasso                       |

<!-- Part 1 | Presenter: Bjarne | Time: 0:20 | Cumulative: 0:35
Points to cover:
- Data, baseline, evaluation and features are shared work. Each of us owns
  one or two model families, so all models use the same inputs and folds.
-->

---

# Problem and why it matters

- **Problem:** predict the hourly day-ahead electricity price in Estonia for the next three days
- **Who benefits:** all who have to use much eletricity
- **Goal:** [What would a successful outcome look like?]

<!-- Part 1 | Presenter: Bjarne | Time: 0:35 | Cumulative: 1:10
Points to cover:
- At 12:00 CET on day D-1 we predict the 72 hourly prices of days D, D+1 and
  D+2 in EUR/MWh.
- Why three days: the day-ahead auction closes at 12:00, tomorrow's prices are
  published about an hour later. Days 2 and 3 nobody knows yet.
- Day 1 matters for traders and battery operators, who bid before the
  auction. Days 2 and 3 matter for anyone planning ahead: charging an electric
  car, running a heat pump.
- Goal from the project plan: beat a naive baseline for each of the three
  days, and see how fast accuracy drops from day 1 to day 3.
Lead into part 2: what data we use and how we make sure the models can't
see the future.
-->

---

# Data and setup

- **Data:** [sources and years]
- **Forecast rule:** [what is known at 12:00 the day before]
- **Evaluation:** [baseline, validation folds, test data kept for the end]
- **Figure:** [e.g. Estonian price 2021–2026]

<!-- Part 2 | Presenter: Miko | Time: 1:00 | Cumulative: 2:10
Points to cover:
- All data is free and needs no API key: Elering day-ahead prices for EE, FI,
  LV, LT and grid data (consumption, production), Open-Meteo weather
  forecasts at six locations in Estonia and Finland, Estonian holidays.
  We use 2021 to Oct 2026.
- Forecast rule: a feature may only use what is known at 12:00 the day
  before. Otherwise the model sees the future.
- Naive baseline: repeat the last known day's prices for all three days.
  Every model has to beat it.
- Evaluation: train 2021-2025 with three validation folds (2023, 2024, 2025),
  MAE in EUR/MWh per forecast day. Test data 01.01.-11.10.2026, used once at
  the end.
- Figure: Estonian price 2021-2026 (2022 crisis, spikes, negative prices).
Lead into part 3: what we have built with this so far.
-->

---

# Progress so far

- **Completed:** [data, cleaning, feature sets]
- **Figure or table:** [one thing you can explain]

<!-- Part 3 | Presenter: Valentin | Time: 0:35 | Cumulative: 2:45
Points to cover:
- Raw data fetched and cleaned to hourly values (notebooks 01, 02).
- Feature set 1: one row per day, the 24 prices of the last known day plus
  weekday and holiday flags, as targets the 72 prices of the next three days.
- Feature set 2: set 1 plus the prices of Finland, Latvia and Lithuania.
- Shared baseline and evaluation for all models (notebook 04).
- Figure idea: one row of the feature set, 24 prices in, 72 prices out.
-->

---

# Blockers and problems

- **Issue:** [e.g. weather forecasts only from 2024]
- **Impact:** [How it affects progress or results]
- **Response:** [What we do about it]

<!-- Part 3 | Presenter: Valentin | Time: 0:25 | Cumulative: 3:10
Points to cover (pick one or two):
- Weather forecasts for 2-3 days ahead only exist from about March 2024.
  Feature set 3 with weather therefore has fewer rows. We compare a smaller
  data set with more features against a larger one with fewer features.
  Miko looks for a longer weather history.
- Messy recent data: 15-minute prices since 01.10.2025, duplicates and gaps
  in the grid data, clock-change days.
- Very different price levels: 2022 energy crisis, spikes up to
  4,000 EUR/MWh, negative prices.
Lead into part 4: the models we trained on this data.
-->

---

# Models so far

- **Built:** [which models, trained on feature set 1]
- **Status:** [compared with a naive baseline on validation data, test data untouched, no numbers]

<!-- Part 4 | Presenter: Alex | Time: 0:30 | Cumulative: 3:40
Points to cover:
- Five model families, first versions on feature set 1: ridge and lasso,
  k-nearest neighbours, random forest, gradient boosting, neural network.
- All run end to end and are compared with the baseline on validation data.
- No numbers yet. The test data is untouched and used once at the end.
-->

---

# Next steps before the final presentation

| Next step                                   | Owner        | Target date  |
| ------------------------------------------- | ------------ | ------------ |
| Run and improve the models on feature set 2 | Alex, Bjarne | [Date]       |
| Feature set 3 with weather data             | Valentin     | [Date]       |
| Longer weather history                      | Miko         | [Date]       |
| All models on the shared evaluation         | everyone     | [Date]       |
| Final run on the test data                  | everyone     | before 15.12 |

**Planned outcome:** [What you plan to accomplish before the final presentation]

<!-- Part 4 | Presenter: Alex | Time: 0:40 | Cumulative: 4:20
Points to cover:
- Planned outcome from the project plan: which features help, which model
  holds up best from day 1 to day 3, and whether the models trained on past
  years predict 2026 well enough to be useful.
- If time is left: combine the models, and estimate how much someone saves by
  charging an electric car on the cheapest day of a three-day window.
- Final presentation on Tue 15.12.
-->
