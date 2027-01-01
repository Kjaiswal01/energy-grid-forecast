# How the project works

## A simple explanation

Think of an electricity provider as a shopkeeper who needs to decide how much milk to stock tomorrow. The shopkeeper looks at the last week's sales and learns when customers usually buy more. Similarly, this project looks at the last week's electricity use and makes a prediction for the next day.

## The journey from old readings to a decision

```mermaid
flowchart TD
  A["Electricity meter readings<br/>Past hourly usage"] --> B["Clean and organize<br/>Fix time order and check gaps"]
  B --> C["Take the previous 7 days<br/>168 hours of history"]
  C --> D["Learn from old examples<br/>Train prediction methods"]
  D --> E["Compare with real readings<br/>Measure prediction mistakes"]
  E --> F["Choose by validation score<br/>Best method for each region"]
  F --> G["Predict future demand<br/>Next 24 hours"]
  G --> H["Show the results<br/>Charts and dashboard"]
```

| Step | What happens | Why it matters |
|---|---|---|
| 1. Read | Load historical hourly electricity readings | The model needs real examples to learn from |
| 2. Clean | Sort by date and identify missing or irregular hours | Avoid learning from unreliable records |
| 3. Prepare | Make examples from 7 days of past electricity use and the next 24 actual hours | Teach the model how past readings relate to the future |
| 4. Learn | Compare a simple method with four machine learning models | Find out which method predicts more accurately |
| 5. Check | Test predictions on later, unseen hours | Measure how well the method works on data it did not learn from |
| 6. Predict | Estimate the next 24 hours from the latest available week | Help planners decide how much energy may be needed |
| 7. Display | Show saved errors and an example forecast in a dashboard | Make results understandable to everyone |

## How do we divide the data?

We keep the time order. Imagine a diary: you can read Monday to Thursday to learn a pattern, then test whether your Friday prediction is correct. You cannot look at Friday first and claim to have predicted it.

```text
Earlier dates                                          Later dates
|--------- 70% training ---------|-- 15% validation --|-- 15% test --|
   learn patterns                    choose model       final check
```

Each example uses 168 past hours to predict the next 24 hours, with a 24-hour step between examples. Windows containing missing or irregular observations are skipped.

## Five prediction methods

| Method | Explanation without technical words |
|---|---|
| Seasonal naive | Assume tomorrow will use the same amount of electricity as the last 24 hours |
| RNN | Learn a pattern from readings in sequence |
| LSTM | Learn longer patterns while keeping useful past information |
| GRU | Learn sequences using a simpler memory mechanism |
| XGBoost | Combine many small decision rules to estimate future usage |

The recurrent models group the previous 168 hourly readings into seven daily steps with 24 features. XGBoost uses all 168 hourly lag values directly. Each model predicts 24 future hourly values.

## How do we know a prediction is good?

Suppose the actual electricity demand was 1,000 MW and the model predicted 950 MW. The absolute mistake is 50 MW, or 5% of the actual amount. This is an illustration, not a measured result.

- MAE = mean of absolute mistakes, in MW.
- RMSE = square root of the mean of squared mistakes, in MW.
- MAPE = mean absolute percentage mistake, excluding zero actual amounts.

The project compares the errors from all five methods. The chosen model for each region is the one with the lowest validation MAE.

## What the dashboard does — and does not do

```mermaid
flowchart LR
 A["Notebook<br/>Train and evaluate"] --> B["Saved comparison results"]
 B --> C["Static browser dashboard"]
 D["Original forecast chart"] --> C
 C --> E["View and filter results"]
```

The dashboard shows real, saved model metrics and the original historical forecast plot. It does not connect to live meters, run TensorFlow in the browser or generate forecasts for the current day.

## Technical reference

- Input: Kaggle PJM Hourly Energy Consumption, 12 regional series.
- Cleaning: chronological sorting; duplicate/irregular hours marked missing; consistent hourly timeline.
- Features: 168 consecutive hourly readings. Targets: 24 future hourly readings.
- Scaling: recurrent model inputs and targets scaled with training statistics only.
- Models: daily naive, SimpleRNN, LSTM, GRU, XGBRegressor.
- Model selection: validation MAE per region; held-out test MAE, RMSE, MAPE.
- Future work: run the tuning experiment, rerun the corrected notebook, and evaluate current demand and weather data before operational use.
