# Online Retail — RFM & churn dashboard

Static export of the BI dashboard from the individual data-engineering project
(ETL → SQLite star schema → EDA → RFM + KMeans → churn model → Airflow DAG → BI).

- `/` — pink theme
- `/blue/` — blue theme

Numbers are computed by the same `update()` function as the live Dash app; the page only switches precomputed views.
Data: UCI Online Retail (public). GBP→UAH rates: NBU API.
