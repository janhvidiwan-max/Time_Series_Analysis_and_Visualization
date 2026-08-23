# Time Series Analysis & Visualization in Python

## 📌 Project Overview

This project demonstrates time series analysis and visualization using Python. The analysis is performed on historical stock market data to identify trends, patterns, seasonality, stationarity and short-term fluctuations.

The project uses Python libraries such as Pandas, NumPy, Matplotlib, Seaborn and Statsmodels.

## 🎯 Objectives

* Analyze stock price data over time.
* Visualize stock price trends.
* Resample daily data into monthly observations.
* Analyze autocorrelation.
* Test stationarity using the Augmented Dickey-Fuller (ADF) test.
* Apply differencing to achieve stationarity.
* Smooth the time series using moving averages.
* Generate visualizations for interpretation.

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Statsmodels
* Jupyter Notebook

## 📂 Project Structure

```text
time-series-analysis-python/
│
├── data/
│   └── stock_data.csv
│
├── notebooks/
│   └── time_series_analysis.ipynb
│
├── src/
│   └── time_series_analysis.py
│
├── outputs/
│   ├── high_price_plot.png
│   ├── monthly_resampling.png
│   ├── acf_plot.png
│   ├── differencing.png
│   └── moving_average.png
│
├── requirements.txt
├── README.md
└── .gitignore
```

## 📊 Analysis Performed

### 1. Stock Price Visualization

The `High` stock price is visualized using a line plot to observe changes over time.

### 2. Monthly Resampling

Daily stock observations are resampled into monthly observations using the mean value.

```python
df.resample("ME").mean(numeric_only=True)
```

This provides a smoother view of long-term trends.

### 3. Autocorrelation Analysis

The Autocorrelation Function (ACF) is used to determine the relationship between observations and their lagged values.

Peaks at particular lags can indicate repeating patterns or possible seasonality.

### 4. Stationarity Testing

The Augmented Dickey-Fuller (ADF) test is used to determine whether the time series is stationary.

The null hypothesis of the ADF test is that the time series contains a unit root and is therefore non-stationary.

A commonly used significance level is:

```text
α = 0.05
```

Decision rule:

```text
p-value < 0.05 → Reject H₀ → Stationary
p-value ≥ 0.05 → Fail to reject H₀ → Non-stationary
```

### 5. Differencing

First-order differencing is performed using:

```python
df["high_diff"] = df["High"].diff()
```

Differencing calculates:

```text
Difference = Current Value - Previous Value
```

It can remove trends and help transform a non-stationary series into a stationary one.

### 6. Moving Average

A rolling mean is used to smooth short-term fluctuations:

```python
df["high_smoothed"] = df["High"].rolling(window=120).mean()
```

The smoothed series makes long-term trends easier to observe.

## 📈 Generated Visualizations

The project generates:

* High Stock Price Over Time
* Monthly Resampled Stock Price
* Autocorrelation Function
* Original vs Differenced Data
* Original Data vs Moving Average

## 🔬 Key Concepts

### Trend

The long-term direction of a time series.

### Seasonality

A repeating pattern occurring at regular time intervals.

### Noise

Random fluctuations that do not follow a predictable pattern.

### Stationarity

A stationary time series has statistical properties that remain relatively stable over time.

### Differencing

The process of subtracting a previous observation from the current observation.

### Autocorrelation

Measures the similarity between a time series and its lagged values.

### Resampling

Changing the frequency of time series observations, such as converting daily observations into monthly observations.

### Moving Average

A smoothing technique that calculates the average of observations within a specified rolling window.

## ▶️ How to Run

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Enter the project directory

```bash
cd time-series-analysis-python
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

### 4. Activate the environment

Windows:

```bash
venv\Scripts\activate
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

### 6. Run the Python script

```bash
python src/time_series_analysis.py
```

### 7. Open the notebook

Open:

```text
notebooks/time_series_analysis.ipynb
```

using Jupyter Notebook or VS Code.

## 📌 Conclusion

This project demonstrates the fundamental workflow of time series analysis in Python. The stock data is visualized, resampled, analyzed for autocorrelation, tested for stationarity, differenced and smoothed using a moving average.

These techniques provide a foundation for more advanced time series forecasting models such as ARIMA, SARIMA and other forecasting approaches.

## 👩‍💻 Author

**Janhvi Diwan**

B.Tech CSE

## ⭐ Future Improvements

* Implement ARIMA forecasting.
* Implement SARIMA for seasonal forecasting.
* Compare multiple forecasting models.
* Calculate forecasting error metrics such as MAE, MSE and RMSE.
* Add interactive visualizations.
* Build a Streamlit dashboard for the analysis.
