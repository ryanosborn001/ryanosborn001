# Hi, I'm Ryan Osborn

I work on data analysis, forecasting and machine learning, mainly in **R**, **SQL** and **Python**. Each project below has a short README with results, a rendered report you can read without installing anything, and the code to reproduce it.

## Projects

| Project | What it does | Tools |
|---|---|---|
| [**Queensland retail forecasting**](https://github.com/ryanosborn001/queensland-retail-forecasting) · [dashboard](https://ryanosborn001.github.io/queensland-retail-forecasting/) | Forecasts 40 years of ABS supermarket turnover with ARIMA and ETS, then measures forecast bias, error by horizon and interval coverage in SQL, tested against the R output (78 automated tests) and shown in an interactive dashboard. | R (fable), SQL (DuckDB), Python, HTML/JS |
| [**California house price prediction**](https://github.com/ryanosborn001/california-house-price-prediction) · [report](https://ryanosborn001.github.io/california-house-price-prediction/) | Goes from linear regression (R² 0.44) to a blend of XGBoost and a neural network with leakage-safe neighbourhood features (cross-validated R² 0.88). | R, XGBoost, keras3, tidymodels |
| [**Scene image classification**](https://github.com/ryanosborn001/scene-image-classification) · [report](https://ryanosborn001.github.io/scene-image-classification/) | Classifies six scene types, from logistic regression (54%) through CNNs built from scratch (86%) to features from three pretrained ImageNet models with ridge regression (95.7%). | R, keras3 / TensorFlow, glmnet |

## Skills

**Languages:** R, SQL, Python · **Modelling:** time-series forecasting (ARIMA, ETS, STL), regression, gradient boosting, neural networks, CNNs, transfer learning · **Tools:** tidyverse, fable / fpp3, tidymodels, keras3, DuckDB, Quarto, Git
