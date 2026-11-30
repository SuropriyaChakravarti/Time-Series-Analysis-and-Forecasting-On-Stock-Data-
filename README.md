# Stock Data Analysis and Portfolio Management

---

## Project Motivation

The basic idea of the project is to perform various data and time-series analysis on the live, present, and past records of stocks. This data-driven approach will help to manage the portfolio of an individual and will eventually increase the profit margin.

---

## Dataset

The data is imported from the `yfinance` library and includes records from the year 2010 onwards for the following tech stocks:
* **AAPL** (Apple)
* **GOOG** (Google)
* **MSFT** (Microsoft)
* **AMZN** (Amazon)

The dataset consists of the following columns:
* **Date**: The date of the stock record.
* **Open**: The opening price of the stock.
* **High**: The highest price of the stock during the day.
* **Low**: The lowest price of the stock during the day.
* **Close**: The closing price of the stock.
* **Volume**: The number of shares traded.
* **Dividend**: Any dividend paid.

---

## Preprocessing Steps

* **Moving Averages**: 10, 20, and 50-day moving averages were calculated for the 'Close' price to smooth out price fluctuations and identify trends.
* **Daily Returns**: The daily percentage change in the 'Close' price was calculated to understand the volatility and return of each stock.

---

## Model Architecture

Several time-series models were implemented and compared for stock price prediction:
* **Facebook’s Prophet**: A forecasting model that is robust to seasonality and holidays.
* **LSTM (Long Short-Term Memory)**: A type of recurrent neural network (RNN) well-suited for time-series data.
    * **Layers**: A sequential model with LSTM layers and a final Dense layer for the output.
    * **Optimizer**: Adam.
    * **Loss Function**: Mean Squared Error.
* **ARIMA (AutoRegressive Integrated Moving Average)**: A statistical model used for analyzing and forecasting time-series data.
* **SARIMA (Seasonal ARIMA)**: An extension of ARIMA that supports seasonal components.
* **XGBoost**: A gradient boosting framework used for regression and classification tasks.

---

## Training Details

* For the LSTM model, the data was split into training and testing sets, and the model was trained for a specified number of **epochs**.
* For ARIMA and SARIMA, the model parameters (p, d, q) were determined using ACF and PACF plots.

---

## Evaluation Metrics

The performance of the forecasting models was evaluated using:
* **Root Mean Squared Error (RMSE)**: To measure the difference between the predicted and actual values.
* **Residual Plots**: To check the distribution and randomness of the model's errors.
* **Comparison plots**: Visual comparison of the forecasted values against the actual stock prices.

---

## Results & Conclusions

The notebook provides a comprehensive analysis of different time-series models for stock price prediction. Each model's performance is evaluated, and the results are visualized. The conclusion is that these models can be used to forecast stock prices with varying degrees of accuracy, which can aid in portfolio management and investment decisions. The LSTM model, in particular, is shown to be effective in capturing the trends in stock price data.
