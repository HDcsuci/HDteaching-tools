# Predictive Analytics

Forecast future outcomes based on historical data. Paste each prompt into an AI assistant with data analysis (for example ChatGPT, Claude or Copilot), in order, and check every output before moving on.

## Simple Linear Regression

**Goal:** Examine the relationship between R&D expenditures and sales revenue

**Techniques:** Regression Analysis, Scatterplots, Trend Lines

Run a regression analysis to determine if higher R&D expenditures are associated with higher sales revenue.

**Prompt sequence**

1. What is the purpose of regression analysis in business analytics? Provide a 2–3 sentence explanation suitable for a business audience.
2. Create a scatterplot with Sales Revenue on the y-axis and R&D Expenditures on the x-axis. Label axes and include a descriptive title.
3. Please insert a trend line into the scatterplot and provide the regression equation and related statistics for that trend line.
4. Provide the regression equation (Sales = a + b × R&D) and regression statistics, including R², slope, and intercept.
5. If R&D expenditures are 5,000,000, what are the predicted sales revenues according to the regression equation?
6. Interpret the meaning of the slope and R² in business terms—what do they tell a manager about R&D effectiveness?

## Multiple Linear Regression

**Goal:** Predict an outcome using multiple predictor variables simultaneously

**Techniques:** Multiple Regression, Multicollinearity, Adjusted R², VIF

Build a model to predict house prices based on square footage, number of bedrooms, age, and location.

**Prompt sequence**

1. Generate 200 house records with: SquareFeet (1000-4000), Bedrooms (2-5), Age (0-50 years), LocationScore (1-10), Price ($)
2. Create a correlation matrix to check for multicollinearity among predictors
3. Build a multiple linear regression model: Price = β0 + β1(SquareFeet) + β2(Bedrooms) + β3(Age) + β4(LocationScore)
4. Report the regression coefficients, standard errors, t-statistics, and p-values for each predictor
5. Calculate R², Adjusted R², and F-statistic for the overall model
6. Calculate VIF (Variance Inflation Factor) for each predictor to check multicollinearity
7. Interpret which variables are statistically significant and by how much they impact price
8. Use the model to predict price for: 2500 sq ft, 3 bedrooms, 10 years old, location score 7

## Polynomial Regression for Non-Linear Relationships

**Goal:** Model curved relationships between variables using polynomial terms

**Techniques:** Polynomial Regression, Quadratic Models, Model Comparison

Analyze the relationship between advertising spend and sales where returns diminish at higher spending levels.

**Prompt sequence**

1. Generate 100 data points with AdvertisingSpend (0-100k) and Sales showing diminishing returns (curved relationship)
2. Create a scatter plot of Sales vs. AdvertisingSpend to visualize the non-linear pattern
3. Fit a linear regression model: Sales = β0 + β1(AdSpend) and report R²
4. Fit a quadratic model: Sales = β0 + β1(AdSpend) + β2(AdSpend²) and report R²
5. Compare the linear vs. quadratic model: Which has better fit? Report R² improvement
6. Create a chart showing both the linear and polynomial trend lines overlaid on the data
7. Interpret: At what advertising spend level do returns start diminishing significantly?
8. Use the polynomial model to predict sales at $75k ad spend

## Logistic Regression for Binary Outcomes

**Goal:** Predict probability of binary outcomes (yes/no, success/failure)

**Techniques:** Logistic Regression, Odds Ratios, Classification Metrics, ROC Curve

Predict whether a loan applicant will default based on credit score, income, and debt-to-income ratio.

**Prompt sequence**

1. Generate 300 loan applications with: CreditScore (300-850), Income ($), DebtToIncome (%), Default (0/1)
2. Fit a logistic regression model: log(odds of default) = β0 + β1(CreditScore) + β2(Income) + β3(DTI)
3. Report coefficients, standard errors, z-scores, p-values, and odds ratios for each predictor
4. Calculate predicted probabilities for all observations
5. Create a confusion matrix using 0.5 probability threshold and calculate: accuracy, precision, recall, F1-score
6. Generate an ROC curve and calculate AUC (Area Under Curve)
7. Interpret: How does a 100-point increase in credit score affect default probability?
8. Use the model to predict default probability for: Credit 650, Income $50k, DTI 35%

## Time Series Stationarity Testing

**Goal:** Test whether a time series is stationary and apply transformations if needed

**Techniques:** Augmented Dickey-Fuller Test, Differencing, ACF/PACF, Stationarity

Analyze monthly revenue data for stationarity before applying forecasting models.

**Prompt sequence**

1. Generate 60 months of revenue data (Jan 2020 - Dec 2024) showing upward trend and seasonality
2. Create a time series plot to visualize the trend and patterns
3. Perform an Augmented Dickey-Fuller (ADF) test for stationarity. Report test statistic, p-value, and conclusion
4. Calculate and plot ACF (Auto-Correlation Function) and PACF (Partial Auto-Correlation Function)
5. Since series is non-stationary, apply first-order differencing: Δ Revenue = Revenue(t) - Revenue(t-1)
6. Perform ADF test again on differenced series and report if it's now stationary
7. Plot the differenced series and compare to original
8. Interpret: What transformation is needed before building an ARIMA forecast model?

## Sales Forecasting with Trend Analysis

**Goal:** Predict future sales based on historical patterns and trends

**Techniques:** Time Series, Trend Lines, Forecasting

Use historical data to project future sales and identify growth trajectories.

**Prompt sequence**

1. Create a line chart showing monthly sales from January 2023 to December 2024
2. Add a linear trend line to the chart and display the equation
3. Based on the trend equation, forecast sales for the next 6 months (Jan-Jun 2025)
4. Calculate the average monthly growth rate from the historical data
5. Create a table showing actual vs. forecasted values with confidence intervals
6. Identify any seasonal patterns or anomalies in the data that might affect forecasts

## Customer Churn Prediction

**Goal:** Identify customers at risk of leaving using classification techniques

**Techniques:** Logistic Regression, Classification, Feature Importance

Build a model to predict which customers are likely to churn based on behavior patterns.

**Prompt sequence**

1. Generate 500 customer records with: CustomerID, MonthsAsCustomer, MonthlySpend, SupportTickets, LastPurchaseDays, ProductsOwned, Churned (Yes/No)
2. Calculate churn rate (percentage of churned customers) in the dataset
3. Run a logistic regression with Churned as dependent variable and all other factors as independent variables
4. Report which factors have the strongest impact on churn (highest coefficient magnitude)
5. Create a table showing predicted vs. actual churn for a sample of 20 customers
6. Based on the model, what characteristics define a high-risk customer profile?

## Demand Forecasting with Seasonality

**Goal:** Predict future demand accounting for seasonal patterns and trends

**Techniques:** Seasonal Decomposition, Moving Averages, Time Series Forecasting

Forecast product demand considering both growth trends and seasonal fluctuations.

**Prompt sequence**

1. Generate 36 months of product demand data (Jan 2022 - Dec 2024) with seasonal peaks in summer
2. Decompose the time series into trend, seasonal, and residual components
3. Calculate 3-month moving average to smooth out short-term fluctuations
4. Identify the seasonal pattern (which months have highest/lowest demand)
5. Using the trend and seasonal components, forecast demand for Jan-Dec 2025
6. Create a chart showing historical data, trend line, and forecasted values with seasonal adjustment
