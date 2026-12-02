# BBQ Sauce Sales Forecast

Group project for Digital Transformation at Constructor University Bremen (Project 4).

We forecast BBQ sauce sales for the next 30 days using daily sales from 2021 to 2026 and German weather data. We also checked if the weather helps the forecast.

## Results

- Forecast for 30 July to 28 August 2026: about 8,090 bottles (likely between 5,989 and 16,510)
- Our model (LightGBM) beats simple rules: 474 vs. 516 bottles error per day
- The weather does not really help (p = 0.99). Season, weekday and recent sales matter most.

## Files

- `BBQ_Forecast_Final_Report.ipynb`: full analysis
- `BBQ_Forecast_Final_Report.html`: same report as a web page
- `BBQ_Forecast_Interactive.pptx`: presentation slides
- `bbq_sauce_sales.csv`, `climate_data_2026.csv`: data

## How to run

```
pip install pandas numpy scikit-learn skforecast lightgbm shap scipy matplotlib holidays jupyter
```

Keep the CSV files next to the notebook and run all cells.

## Team

Atul Garg, Daniel Karumanchi, Sachiel Arokuiam, Chaitanya Bawane, Nitya Bhatia, Sivuyisiwe Mpelane
