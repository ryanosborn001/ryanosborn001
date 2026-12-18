# Hi, I'm Ryan Osborn

I'm a Business Analytics student at Monash University in Melbourne (graduating July 2027). I build data models, dashboards and forecasts in SQL, dbt, Python and R. Outside uni and work I have a great interest in sports analytics, music and literature.

Each project below has a short README with the results, a report you can read without installing anything, and the code to reproduce it.

[LinkedIn](https://www.linkedin.com/in/rosborn001/) · Melbourne, VIC

## Projects

| Project | What it does | Tools |
|---|---|---|
| [**NBA win projections**](https://github.com/ryanosborn001/nba-win-projections) · [live dashboard](https://ryanosborn001.github.io/nba-win-projections/) | Projects every NBA team's 2026–27 final record by blending OpenRAPM player impact ratings (weighted by how much each player plays when available) with opponent-adjusted net rating, then simulates the remaining games 10,000 times with injuries applied game by game, NBA tiebreakers and the play-in. Backtested on nine past seasons, it misses final win totals by 4.8 wins in mid-December (vs 5.6 for carrying the current win % forward), and it rebuilds and republishes itself every night. | R (data.table, httr2), Monte Carlo simulation, ridge regression, HTML/JS, launchd, GitHub Pages |
| [**Olist e-commerce data warehouse**](https://github.com/ryanosborn001/olist-ecommerce-data-warehouse) · [lineage docs](https://ryanosborn001.github.io/olist-ecommerce-data-warehouse/dbt/) · [Power BI report (PDF)](https://github.com/ryanosborn001/olist-ecommerce-data-warehouse/blob/main/docs/olist_sales_report.pdf) | Loads nine linked tables (about 100,000 orders) with a tested Python pipeline, models them into a PostgreSQL star schema with dbt (67 tests, 9 data-quality defects fixed), secures each region with row-level security, and answers revenue, delivery and seller questions with window-function SQL. A four-page Power BI report uses the same security roles and matches the warehouse totals to the cent. | PostgreSQL, dbt, Python (pandas, SQLAlchemy, pytest), Power BI (DAX) |
| [**Queensland retail forecasting**](https://github.com/ryanosborn001/queensland-retail-forecasting) · [dashboard](https://ryanosborn001.github.io/queensland-retail-forecasting/) | Forecasts 40 years of ABS supermarket turnover with ARIMA and ETS, then measures forecast bias, error by horizon and interval coverage in SQL, tested against the R output (78 automated tests) and shown in an interactive dashboard. | R (fable), SQL (DuckDB), Python, HTML/JS |
| [**California house price prediction**](https://github.com/ryanosborn001/california-house-price-prediction) · [report](https://ryanosborn001.github.io/california-house-price-prediction/) | Goes from linear regression (R² 0.44) to a blend of XGBoost and a neural network with leakage-safe neighbourhood features (cross-validated R² 0.88). | R, XGBoost, keras3, tidymodels |
| [**Scene image classification**](https://github.com/ryanosborn001/scene-image-classification) · [report](https://ryanosborn001.github.io/scene-image-classification/) | Classifies six scene types, from logistic regression (54%) through CNNs built from scratch (86%) to features from three pretrained ImageNet models with ridge regression (94.5%). | R, keras3 / TensorFlow, glmnet |

## Skills

**Languages:** R, SQL (PostgreSQL), Python · **Modelling:** time-series forecasting (ARIMA, ETS, STL), Monte Carlo simulation, regression, gradient boosting, neural networks, CNNs, transfer learning · **Data engineering:** dbt, data warehousing (star schema), data-quality testing, row-level security · **Tools:** Power BI (DAX), tidyverse, fable / fpp3, tidymodels, keras3, DuckDB, pandas, SQLAlchemy, pytest, Quarto, Git
