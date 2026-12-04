# econ3916-lab21-arima-prophet
Forecasting U.S. Inflation with ARIMA and Prophet
Objective

I compared how well ARIMA and Prophet forecast monthly U.S. CPI, and checked whether ARIMA beats a naive forecast once both are scored at the same horizon.

Methodology
I pulled monthly CPI (CPIAUCSL, seasonally adjusted) from FRED for January 1990 to July 2026, put it on a monthly grid, filled the one missing month (October 2025) by interpolation, and took logs.
I plotted the ACF and PACF of the differenced log series to guess an order before running any automatic search.
I held out the last 24 months as a test period and let auto_arima choose a non-seasonal order on the rest, with log CPI differenced once. It chose ARIMA(0,1,2) with an intercept.
I tested the residuals with the Ljung-Box test at lags 6, 12, 18 and 24, after dropping the first residual, which is not a real residual.
I fitted Prophet on the same training months and forecast the same 24 test months.
I scored both 24-month forecasts with the Mean Absolute Scaled Error (MASE), which divides each model's error by the one-month naive error on the training months.
I wrote a function, expanding_mae(), that refits ARIMA(0,1,2) before each of the 24 test months using only the months before it, forecasts one month ahead, and averages the absolute errors. I compared it with the naive forecast (last month's value) on the same months.
Key Findings
Model choice: auto_arima picked ARIMA(0,1,2), with an AIC of -3821.21.
Residuals: The Ljung-Box p-values were 0.580278 at lag 6, 0.003352 at lag 12, 0.001321 at lag 18 and 0.002197 at lag 24. The test passes at lag 6 but fails from lag 12 on, so some autocorrelation is left in the residuals around lag 12, even though the series is seasonally adjusted. A next step would be to go back and try a seasonal term or a different order.
24-month forecasts: ARIMA had a MASE of 1.2564 and Prophet 1.9529, so ARIMA's forecast was closer. Both are above 1, but that does not mean either model loses to a random walk: the forecasts run 1 to 24 months ahead, while the MASE denominator is a one-month naive error.
Same-horizon comparison: With ARIMA refitted every month and both forecasts made one month ahead, ARIMA's MAE was 0.00140 against 0.00283 for the naive forecast. ARIMA's error was about half the naive forecast's once the two were compared at the same distance ahead.
