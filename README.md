# Grocery Demand Planning with M5 Sales Data

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/anujag12/grocery-demand-planning/blob/main/grocery_demand.ipynb)

**Question:** how many units should each store prepare per department in the next 7 days, to cut waste and empty shelves?

I forecast demand for 70 store-department series (10 Walmart stores x 7 departments) with gradient boosting, then turn the forecasts into order quantities and compare the cost against a simple baseline.

## Results

| Measure | Result |
|---|---|
| Forecast error (WAPE) on held-back blocks | **8.90%** |
| 4-week same-weekday average (baseline) | 11.36% |
| Linear regression (extra comparison) | 10.89% |
| Error reduction vs best baseline | 21.6% |
| Simulated cost vs the same baseline, same safety margin | **21% to 23% lower** (12% to 28% by 28-day block) |
| Weekend uplift | Weekend days sell 31.3% more than weekdays (95% interval 29.8% to 32.7%) |
| SNAP days, food sales | +10% (CA), +11% (TX), +20% (WI), all p < 0.001 |

How it was tested: 12 test blocks of 28 days (2015-06-22 to 2016-05-22), retrained each time, 7 days ahead. Blocks 1-9 were used to choose the feature set; blocks 10-12 were held back to check it.

## What is in the notebook

1. Data download and 7 automatic quality checks (all pass)
2. Join with outside data: state unemployment (FRED/BLS) and election days (FEC)
3. Exploration: growth, weekday and month patterns, events, SNAP days
4. Statistics: bootstrap interval for the weekend uplift, Wilcoxon test for SNAP days, regression per state
5. Time series: STL trend/weekly season, K-means demand profiles
6. Forecasting: four feature sets against two baselines
7. Order quantities from a service level, with a simulated cost comparison
8. A five-page Gradio and Plotly dashboard: Weekly plan, Sales history, Cost balance, Events, Reliability

## Run it

1. Click the Colab badge above.
2. Accept the [M5 competition rules on Kaggle](https://www.kaggle.com/competitions/m5-forecasting-accuracy).
3. Add your Kaggle key in Colab Secrets (notebook access on), or upload `m5-forecasting-accuracy.zip`. Never type the key into a cell.
4. Run all cells. The dashboard runs in your Colab session only (no public link).

Tested with Python 3.13, pandas 2.2, scikit-learn 1.6, gradio 6.31.

## Limits

- M5 has no stock, waste or cost records, so costs are assumptions and past sales stand in for demand.
- Department totals, not product-level orders.
- One company, three states, 2011-2016. Retrain before using elsewhere.
- The model forecasts low overall (-2.25%) and is weakest on small series: Hobbies 2 has 25.2% error against 7.0% for Foods 3.
- In single stores the model is not always better: the baseline wins in 2 of 40 store cases.
- SNAP effects are mixed with day-of-month, so they are associations, not proof of cause.
- SNAP relates to low-income households. Do not use it to raise their prices or limit their choice.

## Data

[Kaggle M5](https://www.kaggle.com/competitions/m5-forecasting-accuracy) (non-commercial, competition rules), [FRED](https://fred.stlouisfed.org/)/BLS unemployment, FEC election dates ([2012](https://www.fec.gov/resources/cms-content/documents/2012pdates.pdf), [2014](https://www.fec.gov/resources/cms-content/documents/2014pdates.pdf), [2016](https://www.fec.gov/documents/2292/2016pdates.pdf)). No personal data.
