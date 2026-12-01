# Grocery demand planning with Walmart M5 data

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/anujag12/grocery-demand-planning/blob/main/grocery_demand.ipynb)

How many units should a store prepare in each department over the next 7 days? Too much becomes waste, and too little leaves empty shelves.

This project forecasts daily unit sales for 70 store and department series from Walmart's M5 data, tests the forecast against simple methods, and turns it into a suggested quantity. A dashboard lets you explore the plan, past weeks and the sales history.

![Weekly plan in the dashboard](images/dashboard-weekly-plan.png)

## Results

All results come from one run on Google Colab. Costs are assumed, because the data has no stock or waste records. The savings are therefore simulated.

| Question | Result |
|---|---|
| How far is the forecast off? | 8.90 units in every 100, on weeks held back from model selection |
| Compared with simple methods | 11.36 for a 4-week weekday average and 14.19 for copying last week |
| Does the suggested quantity cost less? | 21% to 23% lower simulated cost than a 4-week average given the same safety margin |
| How much does that change by period? | 12% to 28% across twelve 28-day blocks |
| Do single stores always gain? | No. The average did better in 2 of 40 store cases |
| How much more do weekends sell? | 31.3% more units than weekdays (95% interval 29.8% to 32.7%) |
| Does the 80% range hold? | Sales fell inside it on 82% of held-back days |

Calendar and event inputs gave the largest gain in accuracy. Unemployment figures and election dates added nothing, and I report that rather than hide it.

![Forecast error by method](images/forecast-error.png)

## What the project does

1. Loads the M5 data and runs quality checks (gaps, missing values, duplicates, prices).
2. Adds items up to 70 store and department series and joins outside data: monthly state unemployment (with a two-month delay) and election dates.
3. Explores demand with histograms, bar charts, heatmaps and scatter plots.
4. Tests patterns with a block bootstrap, a Wilcoxon test and regression with Newey-West intervals.
5. Splits each series into trend, weekly season and remainder (STL) and groups similar series with K-means.
6. Forecasts 7 days ahead with gradient boosting. Every input is at least 7 days old when the forecast is made.
7. Tests on twelve 28-day blocks, retraining before each one. Nine blocks choose the inputs and three are held back.
8. Turns each forecast into a quantity from the cost of leftovers and the cost of empty shelves.
9. Runs a dashboard inside the notebook.

![Sales events](images/events.png)

## Dashboard

The dashboard has five pages, chosen from a menu on the left.

| Page | What it shows |
|---|---|
| Weekly plan | Units to prepare for any week from 22 June 2015 to 29 May 2016, with expected sales against the week before. For past weeks it also shows what really sold, and the simulated leftovers and missed sales |
| Sales history | Any dates from 2011 to 2016, by store and category, with the forecast against real sales |
| Cost balance | Whether it is cheaper to prepare a little more or a little less |
| Events | How shopping changes around holidays and other events |
| Reliability | How close the forecast was, and which departments are weak |

You can download any weekly plan as a one-page file to print.

![Sales history in the dashboard](images/dashboard-sales-history.png)

![Cost balance in the dashboard](images/dashboard-cost-balance.png)

## Data

| Source | Use |
|---|---|
| [M5 Forecasting - Accuracy](https://www.kaggle.com/competitions/m5-forecasting-accuracy) (University of Nicosia, 2020) | Sales, prices and calendar for 3,049 products in 10 Walmart stores, 2011 to 2016 |
| [FRED](https://fred.stlouisfed.org/), from the U.S. Bureau of Labor Statistics | Monthly unemployment for California, Texas and Wisconsin |
| [Federal Election Commission](https://www.fec.gov/) | Primary election dates for 2012, 2014 and 2016 |

**The M5 data is not in this repository.** Its competition rules allow non-commercial use and do not allow redistribution, so you must accept the rules on Kaggle and download it yourself.

## How to run it

The notebook is written for Google Colab.

1. Accept the rules on the [M5 competition page](https://www.kaggle.com/competitions/m5-forecasting-accuracy).
2. Open `grocery_demand.ipynb` in Colab.
3. Save your Kaggle key in Colab Secrets (`KAGGLE_API_TOKEN`, or `KAGGLE_USERNAME` and `KAGGLE_KEY`) and switch on notebook access. Alternatively, upload `m5-forecasting-accuracy.zip` to the Colab files.
4. Choose Runtime, then Run all. The last cell prints a link to the dashboard. The link works only for you.

If the FRED download fails, run again after a few minutes, or upload `unemployment_CA.csv`, `unemployment_TX.csv` and `unemployment_WI.csv` next to the notebook.

The notebook was run with Python 3.13, pandas 2.2.3, scikit-learn 1.6.1, statsmodels 0.15.0, Gradio 6.31.0 and Plotly 5.24.1. The random seed is 42, and small differences between machines are normal.

## Limitations

- The data has no stock, waste or cost records. A day with zero sales may be an empty shelf, and every saving is simulated.
- The plan gives totals for each department, not orders for each product.
- The data covers one company in three US states and ends in May 2016. Retrain and test on your own data before using it.
- The forecast runs low by about 2% overall, and I did not test why. Small, irregular departments such as Hobbies 2 are the hardest to forecast.
- SNAP days (a US food assistance programme) fall on the same days of each month, so their effect cannot be separated from month-start spending.
- Planned prices and product range are assumed to be known 7 days ahead.
- Food sales rise on SNAP days. The dashboard must not be used to raise prices or limit choice for low-income households.

## Files

| File | Content |
|---|---|
| `grocery_demand.ipynb` | The full analysis, forecast and dashboard |
| `images/` | Pictures used in this page |

The competition data keeps its own terms (see Data above).
# grocery-demand-planning
