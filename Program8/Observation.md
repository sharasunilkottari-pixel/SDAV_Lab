# Observations

## **Additive Decomposition**
Parameters: (n = 72 monthly observations, period = 12)

Output:
- Trend range: 106.23 to 152.61
- Seasonal min: -20.69
- Residual std: 3.7521

Observations:
1. Additive decomposition separates the time series into Observed, Trend, Seasonal, and Residual components.
2. The trend steadily increases from 106.23 to 152.61, reflecting the upward linear slope in the data.
3. The seasonal component repeats every 12 months with a minimum trough of -20.69.
4. The residual standard deviation of 3.7521 represents the remaining random noise after removing trend and seasonality.

## **Moving Average & Holt-Winters Exponential Smoothing**
Comparison of RMSE across smoothing methods:

| Method | Window / Type | RMSE |
| :--- | :---: | :---: |
| Moving Average | w = 3 | 7.8077 |
| Moving Average | w = 6 | 14.5240 |
| Moving Average | w = 12 | 14.5975 |
| Holt-Winters | Additive (trend + seasonal) | 4.0972 |

Observations:
1. Moving average error increases as the window size widens from 3 to 12.
2. A window of 12 completely smooths out the annual seasonal wave, causing the highest RMSE (14.5975).
3. Holt-Winters additive smoothing achieves the lowest RMSE (4.0972) because it explicitly models both trend and seasonality.

## **Stationarity Test (ADF)**
Output:
- Original series: ADF = 1.5265, p = 0.9976 → NOT Stationary
- 1st Difference: ADF = -8.6544, p = 0.0000 → Stationary

Observations:
1. The original series has a very high p-value (0.9976), confirming non-stationarity due to its upward trend and seasonality.
2. Applying first-order differencing removes the trend component.
3. After first differencing, the ADF statistic drops to -8.6544 with p = 0.0000, confirming that the series is now stationary.

## **ARIMA Forecasting**
Parameters: Train = first 60 months, Test = last 12 months, `order=(1,1,1)`, `seasonal_order=(1,1,1,12)`

Output:
- AIC = 307.3881, BIC = 316.6389
- RMSE = 4.4580, MAPE = 2.48%

Observations:
1. The seasonal ARIMA model captures both the non-seasonal and 12-month seasonal dynamics.
2. An RMSE of 4.4580 is very close to the underlying noise level of the series.
3. The MAPE of 2.48% indicates high forecasting accuracy over the 12-month test horizon.
4. From the forecast graph, the red dashed forecast line closely tracks the green actual test values across the full peak-and-trough cycle.

## **More information on graph**
### **Decomposition Graph:**
- **Trend:** Smooth upward diagonal curve showing long-term growth.
- **Seasonal:** Regular sinusoidal wave repeating with constant amplitude every 12 months.
- **Resid:** Scattered fluctuations centered around zero with no obvious remaining pattern.

### **ACF & PACF Graphs:**
- Computed on the 1st-differenced series across 20 lags.
- Significant autocorrelation spikes appear around lag 12, reflecting the remaining annual seasonal structure that motivates using a seasonal ARIMA term (`seasonal_order=(1,1,1,12)`).

### **ARIMA Forecast Graph:**
A. Varying forecast horizon:
- Increasing the forecast horizon increases uncertainty and generally raises RMSE/MAPE.
- Shorter horizons tend to track actual values more closely.

B. Varying model orders (p, d, q):
- Increasing model complexity may lower AIC on training data, but overly large orders risk overfitting and increasing BIC.
- Setting differencing order `d = 0` on a trending series violates stationarity assumptions and degrades forecast quality.
