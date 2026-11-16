# Forecasting Estonian electricity prices three days ahead

Intermediate presentation, Tue 17.11, Dima's Tuesday slot.

**Team:** Alexandru Savu, Miko Fraikin, Valentin Huth, Bjarne Lass.

Slides: https://docs.google.com/presentation/d/1SlHFqIgRuQ_UNTZOC2q_Js8oCAVRewI7gJZ1PsX9iYY/edit?usp=sharing

## Plan

Agreed 11.11. 5 minutes, all four of us present and answer questions
together.

Four parts, one per person. Everyone decides how many slides their part
needs. The time per part is the limit:

| Part | Who      | Topic                                | Time | Cumulative |
| ---- | -------- | ------------------------------------ | ---- | ---------- |
| 1    | Bjarne   | Team, who does what, problem and why | 1:10 | 1:10       |
| 2    | Miko     | Data and setup                       | 1:00 | 2:10       |
| 3    | Valentin | Progress so far, blockers            | 1:00 | 3:10       |
| 4    | Alex     | Models so far, next steps            | 1:10 | 4:20       |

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

---

# Part 1: Bjarne (1:13)

## Title (0:10)

- "Hi, we're Alex, Miko, Valentin and me, Bjarne."
- "We've decided to come up with our own project and are now working on
  forecasting Estonian electricity prices."

## Problem and approach (0:35)

- Point at the dot: "Every day at 12:00 the electricity auction for the next
  day closes. That's when we make our forecast."
- Point at the boxes: "We predict the next three days, 24 hourly prices each,
  so 72 prices in euros per megawatt hour."
- "The day 1 prices get published about an hour later. Days 2 and 3 nobody
  knows yet, so that's where a forecast really helps." Cut this first if over
  time, the timeline shows it.
- "Why it matters: prices change a lot from hour to hour, so knowing them
  early helps to plan when to use electricity."

If asked:

- **Why 12:00?** That's when the day-ahead auction closes. Anything later
  would be cheating, day 1 is already known by then.
- **Why three days?** Day 1 gets published an hour later anyway. The real
  value is in days 2 and 3.
- **How do you know a model is good?** It has to beat a naive baseline that
  repeats the last known day. Miko explains it next.

## Our team (0:28)

- "To get the project to work successfully, we've decided to split up the
  work and define responsible persons for each of the things we have to do."
- Go along the pipeline: "Miko cleaned the data and built the baseline and
  the evaluation. Valentin builds the feature sets and does ridge and lasso.
  Alex does random forest and gradient boosting. I do k-nearest neighbours
  and the neural network."
- "Those are the main roles, but we help each other and decide the important
  things together in a weekly meeting."
- Lead into part 2: "Miko now shows you the data we use."

---

# Part 2: Miko (1:00)

## Data and setup (1:00)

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
- Lead into part 3: what we have built with this so far.

---

# Part 3: Valentin (1:00)

## Progress so far (0:35)

- Raw data fetched and cleaned to hourly values (notebooks 01, 02).
- Feature set 1: one row per day, the 24 prices of the last known day plus
  weekday and holiday flags, as targets the 72 prices of the next three days.
- Feature set 2: set 1 plus the prices of Finland, Latvia and Lithuania.
- Shared baseline and evaluation for all models (notebook 04).
- Figure idea: one row of the feature set, 24 prices in, 72 prices out.

## Blockers and problems (0:25)

Pick one or two:

- Weather forecasts for 2-3 days ahead only exist from about March 2024.
  Feature set 3 with weather therefore has fewer rows. We compare a smaller
  data set with more features against a larger one with fewer features.
  Miko looks for a longer weather history.
- Messy recent data: 15-minute prices since 01.10.2025, duplicates and gaps
  in the grid data, clock-change days.
- Very different price levels: 2022 energy crisis, spikes up to
  4,000 EUR/MWh, negative prices.
- Lead into part 4: the models we trained on this data.

---

# Part 4: Alex (1:10)

## Models so far (0:30)

- Five model families, first versions on feature set 1: ridge and lasso,
  k-nearest neighbours, random forest, gradient boosting, neural network.
- All run end to end and are compared with the baseline on validation data.
- No numbers yet. The test data is untouched and used once at the end.

## Next steps before the final presentation (0:40)

| Next step                                   | Owner        | Target date  |
| ------------------------------------------- | ------------ | ------------ |
| Run and improve the models on feature set 2 | Alex, Bjarne | [Date]       |
| Feature set 3 with weather data             | Valentin     | [Date]       |
| Longer weather history                      | Miko         | [Date]       |
| All models on the shared evaluation         | everyone     | [Date]       |
| Final run on the test data                  | everyone     | before 15.12 |

- Planned outcome from the project plan: which features help, which model
  holds up best from day 1 to day 3, and whether the models trained on past
  years predict 2026 well enough to be useful.
- If time is left: combine the models, and estimate how much someone saves by
  charging an electric car on the cheapest day of a three-day window.
- Final presentation on Tue 15.12.
