# NYC Taxi Demand

What drives demand for New York's yellow taxis, and can it be forecast a month ahead? This study covers 11.5 million trips from May to July 2026, from raw records to a Dash dashboard.

![Hourly trips in July 2026, forecast against actual](docs/forecast.png)

## Main findings

- **Airports are a separate market.** JFK alone brings in 9.7% of revenue with under 4% of the trips. One airport trip is worth about three Manhattan trips.
- **Holidays matter, daily rain does not.** Public holidays cut trips by 28% (95% CI: 21% to 34%). At a daily scale, rain has no significant effect.
- **Demand can be forecast one month ahead** with a 13.3% average error (MAPE), against 15.1% when repeating the last known week. The gain comes almost entirely from the 4 July week; on ordinary weeks, both methods perform the same.
- **Zones fall into four types:** Manhattan core, nightlife, airports, and outer residential areas.

![Top 10 pick-up zones by revenue](docs/revenue.png)

## Approach

1. **Cleaning.** Impossible dates, distances, durations, fares and speeds are removed, each with a documented reason. 94.2% of the trips are kept.
2. **Grouping.** Revenue, demand and tips by pick-up zone.
3. **Pattern mining.** Apriori association rules on trip characteristics.
4. **Forecasting.** Holt-Winters with weekly seasonality, trained on May and June, tested on July.
5. **Clustering.** K-Means on zone behaviour, with the number of groups chosen by silhouette score.
6. **Weather.** Regression of daily demand on NOAA weather data, holidays and trend.

Tools: Python, pandas, statsmodels, scikit-learn, mlxtend, GeoPandas, Plotly, Dash.

## Explore

| File | Content |
|---|---|
| [`DIALLO_notebook.ipynb`](DIALLO_notebook.ipynb) | Full analysis, with every indicator explained |
| [`DIALLO_slides.pdf`](DIALLO_slides.pdf) | Five-minute presentation |
| [`outputs/DIALLO_dashboard.html`](outputs/DIALLO_dashboard.html) | Static export of the dashboard (download it, then open it in a browser) |

## Run it

Requires [uv](https://docs.astral.sh/uv/) and about 6 GB of RAM. The data is included, so the clone is close to 200 MB.

```bash
uv sync
uv run --with jupyterlab jupyter lab
```

Run every cell; the last one starts the dashboard at http://127.0.0.1:8050.

## Limits

- Three months of data cannot show yearly seasonality.
- The model does not know about holidays, which explains its largest errors. Adding a holiday calendar is the obvious next step.
- Daily weather is too coarse to measure the effect of a short storm.

## Team

Thierno Diallo (team lead), Joe Vaseekaran, Lisandru Zuccarelli and Noé Payan, for the Programming for Data Science course at ESILV. Lisandru worked on data cleaning and forecasting.

This is a fork of the [team repository](https://github.com/diallothierno0223/programming_in_ds_taxi_study), with a rewritten README.

Data: [NYC Taxi and Limousine Commission](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page) and NOAA GHCN-Daily.
