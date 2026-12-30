# Hi, I'm Ryan Osborn

I'm a Business Analytics student at Monash University in Melbourne (graduating July 2027). I build data models, dashboards and forecasts in SQL, dbt, Python and R. Outside uni and work I have a great interest in sports analytics, music and literature.

Each project below has a short README with the results and a report you can read without having to install anything. There is also the code to reproduce and it is all open access.

[LinkedIn](https://www.linkedin.com/in/rosborn001/) · Melbourne, VIC

## Projects

| Project | What it does | Tools |
|---|---|---|
| [**NBA player impact (NPV)**](https://github.com/ryanosborn001/nba-npv) · [live dashboard](https://ryanosborn001.github.io/nba-npv/) | Rates every NBA player since 1973–74 by the points he adds per 100 possessions, using play-by-play from 35,000+ games. Predicts the rest of a season better than team averages (correlation 0.46 against 0.39). Updated every night. | R (data.table, glmnet), Python, ridge regression, Monte Carlo simulation, HTML/JS |
| [**Prospect Index (2027 NBA draft)**](https://github.com/ryanosborn001/prospect-index) · [live site](https://ryanosborn001.github.io/prospect-index/) | Scores every 2027 draft prospect by what past picks with the same college stats became. On eight unseen drafts, the version with scouting beat the real draft order (rank correlation 0.51 against 0.46). Includes a mock draft. | R (glmnet), Python, ridge and kernel regression, HTML/CSS/JS, GitHub Actions |
| [**Olist e-commerce data warehouse**](https://github.com/ryanosborn001/olist-ecommerce-data-warehouse) · [lineage docs](https://ryanosborn001.github.io/olist-ecommerce-data-warehouse/dbt/) · [Power BI report (PDF)](https://github.com/ryanosborn001/olist-ecommerce-data-warehouse/blob/main/docs/olist_sales_report.pdf) | Loads 100,000 orders through a tested Python pipeline into a PostgreSQL star schema built with dbt (67 tests). Adds row-level security by region and a Power BI report that matches the warehouse to the cent. | PostgreSQL, dbt, Python (pandas, SQLAlchemy, pytest), Power BI (DAX) |
| [**Queensland retail forecasting**](https://github.com/ryanosborn001/queensland-retail-forecasting) · [dashboard](https://ryanosborn001.github.io/queensland-retail-forecasting/) | Forecasts supermarket turnover from 40 years of ABS data with ARIMA and ETS, then measures accuracy, bias and interval coverage in SQL. Shown in an interactive dashboard. | R (fable), SQL (DuckDB), Python, HTML/JS |
| [**California house price prediction**](https://github.com/ryanosborn001/california-house-price-prediction) · [report](https://ryanosborn001.github.io/california-house-price-prediction/) | Predicts California district house prices, building from linear regression (R² 0.44) to a blend of XGBoost and a neural network. Leakage-safe neighbourhood features lift the cross-validated R² to 0.88. | R, XGBoost, keras3, tidymodels |
| [**Scene image classification**](https://github.com/ryanosborn001/scene-image-classification) · [report](https://ryanosborn001.github.io/scene-image-classification/) | Classifies photos into six scene types. Compares logistic regression (54%), CNNs built from scratch (86%) and pretrained ImageNet features with ridge regression (94.5%). | R, keras3 / TensorFlow, glmnet |

## Skills

- **Languages:** R, SQL (PostgreSQL), Python, JavaScript (with HTML/CSS)
- **Modelling:** time-series forecasting (ARIMA, ETS, STL), Monte Carlo simulation, regression, regularised (ridge) regression and adjusted plus-minus, kernel methods, out-of-sample validation, gradient boosting, neural networks, CNNs, transfer learning
- **Data engineering:** dbt, data warehousing (star schema), data-quality testing, row-level security
- **Tools:** Power BI (DAX), tidyverse, fable / fpp3, tidymodels, keras3, DuckDB, pandas, SQLAlchemy, pytest, Quarto, Git, GitHub Actions

<sub>[·](https://ryanosborn001.github.io/ryanosborn001/)</sub>
