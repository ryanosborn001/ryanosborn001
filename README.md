# Hi, I'm Ryan Osborn

I'm a Business Analytics student at Monash University in Melbourne (graduating July 2027). I build data models, dashboards and forecasts in SQL, dbt, Python and R. Outside uni and work I have a great interest in sports analytics, music and literature.

Each project below has a short README with the results and a report you can read without having to install anything. There is also the code to reproduce and it is all open access.

[LinkedIn](https://www.linkedin.com/in/rosborn001/) · Melbourne, VIC

## Projects

| Project | What it does | Tools |
|---|---|---|
| [**NBA win projections**](https://github.com/ryanosborn001/nba-win-projections) · [live dashboard](https://ryanosborn001.github.io/nba-win-projections/) | Projects every team's final 2026–27 record by blending player impact ratings with opponent-adjusted net rating, then simulating the rest of the season 10,000 times with injuries applied. Backtested on nine seasons and updated every night. | R (data.table, httr2), Monte Carlo simulation, ridge regression, HTML/JS, launchd, GitHub Pages |
| [**NBA player impact (NPV)**](https://github.com/ryanosborn001/nba-npv) · [live dashboard](https://ryanosborn001.github.io/nba-npv/) | Rates every NBA player by the points he adds per 100 possessions this season, from every play. Lineup-adjusted ridge regressions separate each player from his teammates and opponents, and an interactive chart sets each player's value against his salary. Updated every night. | R (data.table, glmnet), ridge regression, HTML/JS, launchd, GitHub Pages |
| [**Olist e-commerce data warehouse**](https://github.com/ryanosborn001/olist-ecommerce-data-warehouse) · [lineage docs](https://ryanosborn001.github.io/olist-ecommerce-data-warehouse/dbt/) · [Power BI report (PDF)](https://github.com/ryanosborn001/olist-ecommerce-data-warehouse/blob/main/docs/olist_sales_report.pdf) | Loads about 100,000 orders through a tested Python pipeline into a PostgreSQL star schema built with dbt (67 tests), with row-level security by region and a Power BI report that matches the warehouse to the cent. | PostgreSQL, dbt, Python (pandas, SQLAlchemy, pytest), Power BI (DAX) |
| [**Queensland retail forecasting**](https://github.com/ryanosborn001/queensland-retail-forecasting) · [dashboard](https://ryanosborn001.github.io/queensland-retail-forecasting/) | Forecasts 40 years of ABS supermarket turnover with ARIMA and ETS, then measures forecast accuracy, bias and interval coverage in SQL, tested against the R output and shown in an interactive dashboard. | R (fable), SQL (DuckDB), Python, HTML/JS |
| [**California house price prediction**](https://github.com/ryanosborn001/california-house-price-prediction) · [report](https://ryanosborn001.github.io/california-house-price-prediction/) | Predicts California district house prices, building from linear regression (R² 0.44) to a blend of XGBoost and a neural network. Leakage-safe neighbourhood features lift the cross-validated R² to 0.88. | R, XGBoost, keras3, tidymodels |
| [**Scene image classification**](https://github.com/ryanosborn001/scene-image-classification) · [report](https://ryanosborn001.github.io/scene-image-classification/) | Classifies photos into six scene types, comparing logistic regression (54%), CNNs built from scratch (86%) and features from three pretrained ImageNet models with ridge regression, which reach 94.5% accuracy. | R, keras3 / TensorFlow, glmnet |

## Skills

**Languages:** R, SQL (PostgreSQL), Python · **Modelling:** time-series forecasting (ARIMA, ETS, STL), Monte Carlo simulation, regression, regularised (ridge) regression and adjusted plus-minus, gradient boosting, neural networks, CNNs, transfer learning · **Data engineering:** dbt, data warehousing (star schema), data-quality testing, row-level security · **Tools:** Power BI (DAX), tidyverse, fable / fpp3, tidymodels, keras3, DuckDB, pandas, SQLAlchemy, pytest, Quarto, Git
