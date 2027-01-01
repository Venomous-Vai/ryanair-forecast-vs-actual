# Ryanair: forecast versus actual

An FP&A style project using Ryanair's published results from FY23 to H1 FY27 (year end 31 March).

**Tools:** Python (pandas, matplotlib), SQL (SQLite), Tableau Public

**Dashboard:** https://public.tableau.com/app/profile/vaibhav.joshi1225/viz/RyanairForecastvsActualH1FY27/RyanairforecastversusactualH1FY27

![Dashboard](ryanair_dashboard.png)

## Question
How well can simple methods forecast Ryanair's revenue and costs, and what explains the gap to actual?

## Run in this order
Install the packages with `pip install -r requirements.txt`, then open the notebooks in Jupyter.

1. `ryanair_01_data.ipynb`: collects 18 quarters, checks the totals and saves them to CSV and SQLite
2. `ryanair_02_forecast.ipynb`: tests three methods, forecasts H1 FY27 and Q3 FY27
3. `ryanair_03_variance.ipynb`: explains the H1 FY27 variance and draws the dashboard

## Results
* In the FY25 and FY26 test, the chosen method missed costs by 3.9% on average and revenue by 7.3%.
* H1 FY27 operating profit was EUR 2,395m against a forecast of EUR 3,352m.
* Fares explain EUR 902m of the EUR 957m shortfall, and fuel EUR 283m. Smaller gains offset part of this.
* Repeating last year's profit (EUR 2,861m) would have been closer than my forecast.
* Q3 FY27 forecast, made on 26 December 2026: operating profit of about EUR 4m, with a range of -38m to +46m.

## Limitations
* The forecast is my own, not Ryanair's internal budget.
* H1 FY27 results were already public, so that part is a backtest. Q3 FY27 was forecast before its results.
* 18 quarters is a small sample, and Easter moves between Q4 and Q1.
* Treating staff, depreciation and maintenance as fixed is a simplification.
* The 2% fare growth for Q3 is my assumption.
* Costs exclude exceptional items (EUR 130.5m in FY23 and EUR 85m in FY26).

## Sources
Ryanair Holdings plc results releases for H1, Q3 and full year FY24, H1, Q3 and full year FY26, and H1 FY27, from investor.ryanair.com and sec.gov. October and November 2026 passengers are from Ryanair's monthly traffic updates.
