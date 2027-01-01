# Energy Grid Forecast

### Helping electricity providers prepare for the next 24 hours

A machine learning case study that uses past electricity consumption to estimate future demand. The goal is to help a power grid plan how much electricity to supply, before people actually need it.

**[Interactive dashboard](https://kjaiswal01.github.io/energy-grid-forecast/)** · **[Simple architecture](ARCHITECTURE.md)** · **[Google Colab notebook](notebooks/ML_CaseStudy.ipynb)** · **[Results](results/model_comparison.csv)**

> Historical research project. The dashboard shows saved experiment results, not live electricity data. GitHub Pages must be enabled before the dashboard link works.

## Why does this matter?

Imagine a city where thousands of homes switch on fans, televisions and air conditioners at the same time. The electricity provider must prepare enough power for everyone. Producing too little may lead to shortages, while producing too much can waste resources and money.

This project studies old electricity records, learns repeating patterns and predicts how much power the grid may need during the next 24 hours.

## Project at a glance

| | What it means |
|---|---|
| 12 regions | Electricity data from 12 regional datasets |
| 5 prediction methods | Four machine learning models and one simple comparison method |
| 7 days | Past hourly readings used to make each prediction |
| 24 hours | Future demand predicted in one forecast |

## How it works

```mermaid
flowchart TD
    A["Previous electricity readings<br/>What people used in the past"] --> B["Clean the records<br/>Put readings in time order"]
    B --> C["Look at the previous 7 days<br/>168 hourly readings"]
    C --> D["Learn the patterns<br/>Compare five prediction methods"]
    D --> E["Check predictions<br/>Compare against real past readings"]
    E --> F["Choose a model for each region<br/>Use validation error"]
    F --> G["Predict the next 24 hours"]
    G --> H["View forecasts and errors<br/>Interactive dashboard"]
```

**Simple example:** If electricity use usually rises in the evening, the model can learn this from past readings. It may then predict higher demand the following evening. This is a general example, not an additional measured result.

[Read the detailed architecture in simple language →](ARCHITECTURE.md)

## What the project actually achieved

| Model | Average MAE (MW) ↓ | Average RMSE (MW) ↓ | Average MAPE (%) ↓ |
|---|---:|---:|---:|
| Seasonal naive | 807.81 | 1123.36 | 7.44 |
| RNN | 511.24 | 744.76 | 4.64 |
| LSTM | 510.61 | 736.83 | 4.62 |
| GRU | 505.73 | **736.75** | **4.56** |
| XGBoost | **504.28** | 751.11 | 4.60 |

*These are the original notebook's saved test results, averaged equally across 12 regions. Lower values indicate smaller forecast errors.*

- **XGBoost** had the lowest average absolute error, reducing MAE by **37.57%** relative to the baseline.
- **GRU** had the lowest average percentage error (**4.56%**) and lowest average RMSE.
- No single model is automatically the best for every region. Regional model choice uses validation MAE.

### What do these terms mean?

- **MAE:** Typical difference between predicted and actual electricity demand, in megawatts.
- **RMSE:** Similar to MAE, but gives larger mistakes more importance.
- **MAPE:** Average difference expressed as a percentage; zero actual values are excluded.

## Example forecast

![Original PJME regional 24-hour forecast from the notebook](docs/assets/pjme_forecast.png)

The original plot shows the predicted next 24 hours after the last historical PJME reading. It is not today's forecast.

## Technology used

| Technology | Why it is used |
|---|---|
| Python, Pandas & NumPy | Read, clean and organize the electricity data |
| TensorFlow / Keras | Train RNN, LSTM and GRU models |
| XGBoost | Learn patterns from previous hourly readings |
| Matplotlib | Draw graphs and compare model results |
| HTML, CSS & JavaScript | Make an interactive dashboard |
| GitHub Pages | Host the dashboard as a static website |

## Project files

```text
energy-grid-forecast/
├── README.md                  # Start here
├── ARCHITECTURE.md             # How everything works
├── notebooks/
│   └── ML_CaseStudy.ipynb      # Complete training experiment
├── results/                    # Saved model comparisons
│   ├── model_results.csv
│   ├── model_comparison.csv
│   └── selected_models.csv
├── docs/                       # Interactive dashboard
│   ├── index.html
│   ├── data.js
│   └── assets/
├── requirements.txt            # Python libraries
└── .gitignore                  # Keep private/local files out
```

## Reproduce the experiment

1. Download [Hourly Energy Consumption (PJM)](https://www.kaggle.com/datasets/robikscube/hourly-energy-consumption).
2. Open the notebook in Google Colab. Upload the data archive as `archive.zip`.
3. Run the notebook from top to bottom. The models learn from earlier observations and are evaluated on later observations.
4. For running on your computer, install dependencies with `pip install -r requirements.txt` and place `archive.zip` in the working directory.
5. Open `docs/index.html` in a browser to explore the archived results, or visit the deployed GitHub Pages dashboard.

The raw dataset is not included in this repository. The current notebook edition fixes missing definitions and includes a tuning experiment whose results still need to be measured. It has not been independently retrained after these corrections. The full set of 288 historical forecast values was not present in the notebook's saved display, so the dashboard includes only the original PJME forecast chart rather than fabricated values.

## Business recommendation

An electricity company could use a regional forecasting model to better plan supply. Validate it with current data, compare it against a simple baseline and keep reserves for unexpected demand.

**Limitations:** The experiment uses historical usage only. Weather, holidays, outages, population changes and other factors can affect future demand. The dashboard is a research demonstration, not a live operational control system.

## Credits and AI usage

PJM historical electricity data: [Kaggle Hourly Energy Consumption](https://www.kaggle.com/datasets/robikscube/hourly-energy-consumption). Academic ML case study, Team 5. AI assistance was used for notebook review, missing-definition corrections, documentation and dashboard preparation. Training results shown here came from the original notebook. Tuning and a clean rerun remain to be verified.
