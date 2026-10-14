**Project name:** Forecasting Estonian electricity prices three days ahead

**Project members:** Alexandru Savu, Miko Fraikin, Valentin Huth, Bjarne Lass.
Bjarne would take the team lead. That means keeping the deadlines and
running the weekly call, next to a normal task like everyone else.

We split the work by responsibility. The person responsible does most of the
work in their step, but we help each other, work in pairs when it makes sense
and look over each other's work.

| Responsible for | Step                                                  |
| --------------- | ----------------------------------------------------- |
| [name]          | data cleaning, naive baseline and evaluation function |
| [name]          | feature set and ridge/lasso                           |
| [name]          | random forest and gradient boosting                   |
| [name]          | k-nearest neighbours and neural network               |

Once a week we have a short call. We go through what is done, what blocks us
and what comes next, and we write down a few notes.

## Problem statement

We want to predict the hourly day-ahead electricity price in Estonia for the
next three days. The price for tomorrow is fixed at noon in an auction, but the
prices after that are not known yet. Anyone who plans ahead needs them, for
example when charging an electric car, running a heat pump or bidding with a
battery.

At 12:00 CET on day D-1 we predict the 72 hourly prices of days D, D+1 and D+2
in EUR/MWh. Since 1 October 2025 the exchange publishes 15-minute prices, so
the hourly target is the mean of the four values in that hour.

## Objectives

- Beat a naive baseline on the mean absolute error (MAE) for each of the three
  days. The baseline is the price of the same hour on the last known day.
- Show how fast the accuracy drops from day 1 to day 3 and which model holds
  up best.
- Show that a model trained on the past years predicts the unseen months of
  2026 well enough for this kind of forecast to be useful.
- Compare feature sets, so that we can say which features help and which do not.

We do not set a number yet, because we first need the error of the naive
baseline. Once we know it, in the week of 25.10, we set a target for how much
lower our error should be.

If there is time left, we would like to estimate how much someone saves by
charging an electric car on the cheapest day of a three-day window.

## Data

We use free public data without an API key. Everything is downloaded already
and we had a first look at it in a notebook.

| Source             | Content                                                    | What we have                                         |
| ------------------ | ---------------------------------------------------------- | ---------------------------------------------------- |
| Elering            | day-ahead prices for EE, FI, LV, LT                        | from 2010 (FI), 2012 (LT), 2013 (EE, LV) to Oct 2026 |
| Elering            | consumption and production, measured and planned           | 2010 to Oct 2026                                     |
| Open-Meteo         | weather forecasts, six locations in Estonia and Finland    | 2020 to Oct 2026                                     |
| Open-Meteo         | forecasts issued 1 to 3 days earlier                       | from 2024                                            |
| Open-Meteo         | actual weather, only for a comparison and not as a feature | 2020 to Oct 2026                                     |
| `holidays` package | Estonian public holidays                                   | 2010 to 2026                                         |

What we saw in the raw files:

- The prices switch from hourly to 15-minute values on 1 October 2025, in all
  four countries.
- The early years have gaps with whole days missing. In the rows we looked at,
  it was one day per week.
- The system data has duplicates (343 rows in the measured part, 312 in the
  planned part), and some columns are empty or half empty.
- Prices in Estonia range from about -60 to 4000 EUR/MWh, and 2022 looks very
  different from the other years.
- The forecasts that were issued 1 to 3 days earlier only exist from 2024, with
  gaps at the start.

We start the training in 2021. The older price data stays available, but the
weather forecasts only start in 2020.

In the cleaning we average the 15-minute data to hourly in UTC, convert to
Estonian time afterwards, remove duplicates and deal with the gaps. After that
we build the features.

## Methodology

This is supervised regression, and we predict 72 prices (3 days times 24
hours). The models we want to compare are

- a naive baseline,
- ridge and lasso regression,
- random forest and gradient boosting,
- k-nearest neighbours, which looks for the most similar past days and averages
  their prices,
- a neural network (MLP) in Keras, with a fixed time budget, because it takes
  much more time than the others.

The same person looks after k-nearest neighbours and the neural network. The
neighbours model is quick to build, so it comes first. We train the different
models and compare their results.

### Features

The features decide a lot, so we build them in steps and compare.

1. Prices and calendar. These are the prices of the day before, the same hour
   one week earlier, some daily statistics, weekday, month and holidays. Every
   price feature has the right delay, so that it is known at 12:00 on day D-1.
2. Weather. We add the forecasts at the six locations (temperature, wind, cloud
   cover and radiation). For day 2 and 3 we use the forecasts that were issued
   earlier.
3. Neighbours. We add the prices of the neighbouring countries with a delay, and
   maybe the grid data.

We do not know yet how many features we end up with. We guess somewhere between
50 and 300, depending on how we lay out the data, and we decide that in the
first week. All models start with the same features, so that we compare the
models and not the inputs. Some models need the numbers scaled first, and
k-nearest neighbours may work better with fewer features. If that is the case,
we try it in a later round.

### Working in rounds

We want to work in rounds and not in one long chain. A round means we build the
features, train the models, look at the results and then change the features.

- Until 25.10 we do the cleaning, the baseline, the evaluation function and a
  first feature set.
- Until 08.11 we train the first versions of the models on it.
- Then we look at what works. The lasso weights and the feature importance of
  the tree models should show which features matter and which do not. We remove
  some, add new ones and train again.
- We expect two or three rounds, and the later ones should go faster because the
  models and the evaluation already exist.

## Evaluation

We use the mean absolute error per hour in EUR/MWh.

We train on 2021 to 2025 and use rolling validation inside that period to tune
the models and to decide on features. The splits are defined by date in the
shared evaluation function, so everyone validates on exactly the same folds, and
we set the random seed of all models to the same number.

The test period is January to August 2026. We keep it untouched during the
rounds and use it once at the end to compare all models. We report the error per
day ahead, per hour of day and per month, relative to the baseline, and we look
at the worst days.

## Expected challenges

- Price spikes and negative prices can make a few days dominate the error, so we
  use the MAE and look at the worst days separately.
- The market changed during our data, with the energy crisis in 2022 and the
  switch to 15-minute prices.
- The raw data has missing days and duplicates that we have to handle before
  anything else.
- For day 2 and 3 the earlier forecasts only exist from 2024, so those models
  either train on a shorter period with weather or on a longer period without
  it. We want to compare both.
- Nothing may leak. A feature may only use what is known at 12:00 on the day
  before.
- The neural network takes much more time than the other models.

## Resources and tools

We write the code in Python in Google Colab notebooks, like in the practical
sessions and homeworks. We use pandas and numpy for the data, requests to
download it from the Elering and Open-Meteo APIs, matplotlib for the plots and
scikit-learn for ridge, lasso, k-nearest neighbours, random forest and gradient
boosting. For the neural network we use Keras, which we already know from the
deep learning practical sessions. The free version of Colab should be enough
for our data, which is about 100 MB, so we do not need extra resources. We share
notebooks and data in a private GitHub repo.

## Questions for further guidance

- Is the scope right for this project? We plan a naive baseline and four model
  families (linear, nearest neighbours, trees and a neural network) for three
  days ahead, in two or three rounds of feature work. Should we reduce it or
  add something?
- Is our evaluation sound? We tune and choose features with rolling validation
  inside 2021 to 2025 and use January to August 2026 only once at the end. For
  day 2 and 3 we use weather forecasts that were issued one to three days
  earlier as features. Do you see a leakage problem there?
- What do you expect to see in the 5-minute intermediate presentation on 17.11,
  results of the first models or more of a plan?

## Milestones and timeline

| Week | Date  | Planned activities                                                             |
| ---- | ----- | ------------------------------------------------------------------------------ |
| 6    | 18.10 | Raw data downloaded and explored, cleaning started, plan submitted             |
| 7    | 25.10 | Cleaned hourly dataset, naive baseline, evaluation function, first feature set |
| 8    | 01.11 | First models on the feature set (ridge/lasso, random forest, kNN)              |
| 9    | 08.11 | First versions of gradient boosting and the neural network, first comparison   |
| 10   | 15.11 | Second round of features, retrain, slides for the intermediate presentation    |
| 11   | 22.11 | Intermediate presentation on 17.11, then feedback into the features            |
| 12   | 29.11 | Third round, tuning and cross-validation                                       |
| 13   | 06.12 | Final models, test period run once                                             |
| 14   | 13.12 | Result analysis and final slides                                               |
| 15   | 20.12 | Final presentation on 15.12, team evaluation by 20.12                          |

We meet every week for a short call. The homework deadlines (1.11, 15.11, 6.12)
come first, so we keep those weeks light.
