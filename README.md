# An Advisor Neural Network framework using LSTM-based Informative Stock Analysis Implementation Experiment

This notebook will contain the experimentation of **Advisor Neural Network framework using LSTM-based Informative Stock Analysis** which will be written in Python.

The steps of implementation is
1. Data Acquisition
2. Data Preparation and Feature Engineering
3. Model Building
4. Model Evaluation and Advice Unit Procedure
5. Summary

We will set the scope:
- Data range: **2024-09-30** to **2025-09-22**
- Stocks: 20 US Stocks

## 1. Data Acquisition
There are two main datasets that we need to acquire as the input
1. OHLC data
2. Historical Stock News

All datasets will be acquired by scrapping the internet utilizing packages from `yfinance` and `finnhub`.

Details of the data acquisition will be explained in each subchapter below.

### 1.1 OHLC Data

Stock open, high, low, close (OHLC) data will be obtained through `yfinance` python package. We will obtain 20 US Stocks for our experiment baseline.

### 1.2 Historical Stock News

For historical stock news, we will utilize `finnhub` package to retrieve the 20 stocks data. This operation will require API key which can be retrieve by signing up to finnhub website.

Once we retrieve the API key, we start by initiating finnhub client.

## 2. Data Preparation and Feature Engineering

We will prepare the data to used in the modelling section. We will focus on
1. Generate technical indicators data through OHLC data.
2. Generate sentiment on the stock news data using finBERT.
3. Merging collected data.

### 2.1 Generate Technical Indicators

Now that we have OHLC data, we can generate technical indicator data. The generations will utilize package `ta`.

### 2.2 Genarate Sentiment

Since the news data doesn't have sentiment score, we will generate sentiment score using finBERT.

The sentiment analysis will be based on the news headline

### 2.3 Merge data & Add Seasonal Data

With our stock and news data ready, then we merge them into one dataframe.

After merging, we add the seasonality variable by infering from `date` variable.

## 3. Model Building

The model will be built based on the paper proposed solution and there will be a model for each stocks data

## 4. Model Evaluation and Advice Unit Procedure

We will look at how the model perform and simulating the advice unit to select next day stock suggestion.

### 4.1 Model Evaluation

Model are evaluated using `MAE`, `MSE`, and `RMSE` as shown on table below.

Furthermore, `directional accuracy`(true positive/true negative) value are also shown to score the model which will be used in the advice unit first step.

**Note**: the Daily Return value are set to float not percentage.

### 4.2 Advice Unit

As the paper proposed, advice unit will composed of 2 phase
1. **Stock Selection**: selecting stock with predictable behaviour (who had high score/directional accuracy)
2. **Advice Production**: selecting stock with high daily return prediction

Lastly, we will compare the model with other simple forecast methods.

#### 4.2.1 Stock Selection

From our 20 stock collection, we will select K stock to be sorted and process to advice production.

In this experiment we will assign `K=10`

Then we sort them by their score / `directional_accuracy` in descending order and choose 10 top row.

#### 4.2.2 Advice Production

After selecting K stocks, in this case 10 stocks, we then sort them by their `next_day_prediction` to select M stock to be bought in the next day.

In this case `M=5`

In summary, we will select:
- DIS
- COST
- BA
- NFLX
- INTC

as our suggested stock for the next day.

Lastly we compare our result with the test result

### 4.3 Other Model Comparison

We will extend our experiment by comparing our result to other simple forecasting method. In this case we will compare it to ARIMA and Exponential Smoothing.

## 5. Summary

The advice unit only correctly predict 1 out of 5 stock. This inaccuracy is most likely happening due to:
- Insufficient data mainly due to limited news source.
- Many news are categorized as neutral news.

So future experiment must consider to:
- increase data range.
- acquire more historical news data.
