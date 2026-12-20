# Electricity Demand Analysis (India)

Hourly analysis of all-India electricity demand using Python.

## Data
- Source: Grid-India data via Mendeley Data (CC BY 4.0)
- Period: Jan 2024 to Jun 2025, hourly
- 12,984 records after removing 6 invalid rows

## Key Findings
- Average demand: about 194,000 MW
- Peak demand: 248,688 MW on 30 May 2024 at 2 PM
- Lowest around 3 AM, highest around 10 AM, small rise at 7 PM
- Highest months: May-June 2024. Lowest: Nov-Dec 2024
- Sunday demand is about 4% lower than weekdays

## Charts
![Hourly](hourly_demand.png)
![Monthly](monthly_demand.png)
![Weekday](weekday_demand.png)

## Files
- electricity_analysis.ipynb: full analysis
- cleaned_electricity_data.csv: cleaned data
- January 2024- June 2025.xlsx: original data

## Tools
Python, pandas, matplotlib, Jupyter Notebook

## Demand Forecasting (Next-Hour)
- Model: Random Forest, trained on 2024 data, tested on Jan-Jun 2025 (4,200 hours)
- Features: demand 1, 24 and 168 hours ago, plus hour, weekday and month
- Result: 1.39% average error (MAPE), about 2,729 MW
- Baseline ("same hour as yesterday"): 3.07% error, so the model is more than twice as accurate
- Limitation: this is a next-hour forecast, because it uses the previous hour's actual demand

![Forecast](forecast_vs_actual.png)
