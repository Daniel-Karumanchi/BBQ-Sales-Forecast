# BBQ Sauce Sales – 30-Day Forecast

**Digital Transformation · Project 4: Time Series Forecasting with Machine Learning**
Constructor University, Bremen

We forecast how many bottles of BBQ sauce will be sold in the **next 30 days**, using 5.5 years of daily sales and daily German weather data. We also test whether the weather really helps the forecast.

## Key results

| | |
|---|---|
| **Forecast 30 Jul – 28 Aug 2026** | **≈ 8,090 bottles** (80% range: 5,989 – 16,510) |
| Same period last year | 8,959 bottles |
| Daily error on unseen test data (MAE) | **474** bottles/day vs. 516 for the best simple baseline (8% better) |
| Error on the 30-day total | **24%** vs. 35% for the best baseline |
| Does weather help? | **No.** With vs. without weather: 474 vs. 475 bottles/day, p = 0.99. Weather explains only about 6% of the model's decisions. |

**In one sentence:** the calendar (season and weekday) and recent sales predict demand, and the weather does not.

## Files in this repository

| File | What it is |
|---|---|
| `BBQ_Forecast_Final_Report.ipynb` | Main notebook: the full analysis, from raw data to the final forecast |
| `BBQ_Forecast_Final_Report.html` | The same report as a web page. Download it and open it in any browser; no Python needed. |
| `BBQ_Forecast_Interactive.pptx` | Presentation slides (clickable menu) |
| `bbq_sauce_sales.csv` | Daily bottles sold, 3 Jan 2021 – 29 Jul 2026 |
| `climate_data_2026.csv` | Daily Germany-wide temperature, rain and sunshine (DWD) |
| `bbq-sales-forecasting.zip` | Earlier script version of the project (Python scripts + Streamlit dashboard) |

## How we did it (7 steps)

1. **Pre-processing:** merged the two files and averaged one date that appeared twice in the weather data. Turned the data into a continuous daily series, where days without a record count as 0 sales.
2. **Train-test split (in time order):** train Jan 2021 – Aug 2025, validation Aug 2025 – Jan 2026, test Jan – Jul 2026. The validation and test periods are 180 days each, i.e. 6 windows of 30 days.
3. **Feature engineering:** past sales (lags), 7- and 28-day averages, weekday, season, German holidays, Easter / Father's Day, and 12 weather features.
4. **Hyperparameter tuning:** grid search over 108 combinations for LightGBM (Tweedie loss) and Random Forest, using skforecast.
5. **Feature selection:** RFECV, plus a direct test of the same model with and without weather.
6. **Model validation:** backtesting on the hidden test period, retraining every 30 days. Compared against two simple baselines.
7. **Forecast:** retrained on all data and forecast the next 30 days with an 80% uncertainty range. Future weather = the long-term average for each calendar day.

**Main model:** LightGBM with a Tweedie loss. It handles many zero days and a few very large orders well.

## How to run it

1. Install Python 3.12 or newer.
2. Install the libraries:
   ```bash
   pip install pandas numpy scikit-learn skforecast lightgbm shap scipy matplotlib holidays jupyter
   ```
3. Keep the two CSV files in the same folder as the notebook.
4. Open `BBQ_Forecast_Final_Report.ipynb` in Positron, VS Code or Jupyter and click **Run All**. It takes about 1–5 minutes.

## Recommendations for the company

- Plan production around the **March–June season**, not around weather forecasts.
- Use the **30-day total and its range** for stock planning. The upper end shows how much safety stock is needed.
- To improve the forecast, collect **order-level data** (customers, promotions) rather than more weather data.

## Team

- Atul Garg
- Daniel Karumanchi
- Sachiel Arokuiam
- Chaitanya Bawane
- Nitya Bhatia

**Tools:** Python, pandas, skforecast, LightGBM, scikit-learn, SHAP
