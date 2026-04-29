Objective:
To model and forecast gold price dynamics by combining:
  - Historical price behavior (time series modeling)
  - Macroeconomic drivers influencing gold markets


Dataset:
The analysis uses monthly data (2010–2026) for:
  - Gold price (XAU/USD)
  - US Dollar Index (DXY)
  - Volatility Index (VIX)
  - US 10-Year Treasury Yield
  - Consumer Price Index (CPI)
Data is sourced programmatically using financial APIs such as yfinance.

Methodology
1. Data Preparation
Data collection and alignment
Handling missing values
Log transformations and differencing to ensure stationarity
2. Model Selection
Optimal parameters selected using auto_arima (pmdarima)
Seasonal and non-seasonal components considered
3. Model Implementation
SARIMAX model fitted using statsmodels
Inclusion of exogenous macroeconomic variables
4. Model Validation
Residual diagnostics
Statistical significance of variables
Model performance evaluation


Scenario Analysis

The model is used to simulate future gold price paths under different macroeconomic conditions:

- Bull Case
Weak USD, higher volatility, declining yields, moderate inflation
- Base Case
Stable macroeconomic environment
- Bear Case
Strong USD, low volatility, rising yields, low inflation

Each scenario produces projected price trajectories with confidence intervals.

Key Insights
- Macroeconomic variables enhance forecasting accuracy compared to univariate models.
- Gold prices show sensitivity to USD strength, market volatility, and interest rates.
- Scenario analysis provides a practical framework for forward-looking insights.

Tools and Libraries:
  Python
  Pandas
  NumPy
  Matplotlib
  Statsmodels
  Pmdarima
  YFinance
