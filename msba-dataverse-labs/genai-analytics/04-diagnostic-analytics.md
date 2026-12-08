# Diagnostic Analytics

Investigate why events occurred using statistical techniques. Paste each prompt into an AI assistant with data analysis (for example ChatGPT, Claude or Copilot), in order, and check every output before moving on.

## Benford's Law Analysis

**Goal:** Detect anomalies in data using first-digit distribution

**Techniques:** Benford's Law, First-Digit Analysis, Chi-Square Test

Compare the first-digit distribution of 2010 country populations against Benford's Law to identify data quality issues.

**Prompt sequence**

1. What is Benford's Law, and under what conditions is it expected to hold? Provide a 2–3 sentence explanation suitable for a business audience.
2. Create a new column first_digit that contains the leading digit (1–9) of each positive 2010 population value. Exclude zeros or non‑positive entries. Show the first 10 rows with this column.
3. Please perform Benford's Analysis on the first digit for each country. (Expect a table for digits 1–9 with: actual count, actual proportion, Benford theoretical proportion p(d) = log10(1 + 1/d), and the difference actual − theoretical.)
4. Run a statistical test to determine if the distribution of first digits is different from the theoretical distribution. (It will run a Chi-Square Goodness of Fit Test). (Record the statistic, degrees of freedom, and p‑value.)
5. Please provide a histogram comparing actual counts to theoretical Benford's Law Counts.

## KPI Difference Analysis

**Goal:** Test whether selected supply chain KPIs are different for Home Depot and Lowes

**Techniques:** Hypothesis Testing, T-Tests, KPI Analysis

Compare asset turnover, inventory-to-sales ratio, and inventory turnover between Home Depot and Lowes from 2005-2023.

**Prompt sequence**

1. Please generate descriptive statistics for Home Depot from 2005 through 2023. Do not generate statistics for the year column. Please round the numbers to two decimals.
2. Please generate descriptive statistics for Lowes from 2005 through 2023. Do not generate statistics for the year column. Please round the numbers to two decimals.
3. Please conduct a two-tailed pair t-test for AssetTurnOver, comparing Home Depot to Lowes from 2005 through 2023.
4. Please conduct a two-tailed pair t-test for Inventory-to-Sales, comparing Home Depot to Lowes from 2005 through 2023.
5. Please conduct a two-tailed pair t-test for InventoryTurnovers, comparing Home Depot to Lowes from 2005 through 2023.
6. Please create a scatterplot for asset turnover values from 2005 through 2023 for both Home Depot and Lowes. Use blue #1F449C for Lowes. Show every two years on the X-axis. Start the Y-axis at 0. Place the legend at the bottom of the chart.

## Data Quality Verification

**Goal:** Verify data integrity and identify potential errors or inconsistencies

**Techniques:** Data Validation, Consistency Checks, Statistical Verification

Systematically check data quality before analysis to ensure reliable results.

**Prompt sequence**

1. Show the first 10 rows and last 10 rows of the dataset to verify structure
2. Check for missing values in each column and report the count
3. Identify any negative values in columns that should only contain positive numbers (prices, quantities, etc.)
4. Calculate basic statistics (mean, median, min, max) for numeric columns to identify outliers
5. Verify that date columns are in correct format and within expected range
6. Check for duplicate records based on ID or key columns

## Correlation Analysis

**Goal:** Identify relationships between variables to understand what drives outcomes

**Techniques:** Correlation Matrix, Scatter Plots, Heatmaps

Analyze which factors are most strongly correlated with sales performance.

**Prompt sequence**

1. Generate data with 100 stores: StoreID, Sales, FootTraffic, AdvertisingSpend, CompetitorDistance, StoreSize
2. Create a correlation matrix showing relationships between all numeric variables
3. Identify the top 3 variables most strongly correlated with Sales
4. Create scatter plots for the 3 strongest correlations with Sales
5. Generate a heatmap visualization of the correlation matrix with color coding
6. Interpret what the correlations suggest about drivers of sales performance

## Root Cause Analysis with Drill-Down

**Goal:** Systematically investigate causes of performance issues or anomalies

**Techniques:** Hierarchical Analysis, Variance Decomposition, 5 Whys

Investigate why Q4 sales dropped by breaking down by region, product, and customer segment.

**Prompt sequence**

1. Generate quarterly sales data showing Q4 2024 down 15% vs Q4 2023 for a retail company
2. Break down the 15% decline by geographic region (North, South, East, West)
3. For the region with largest decline, break down by product category (Electronics, Apparel, Home)
4. For the worst-performing category, break down by customer segment (New, Returning, VIP)
5. Create a waterfall chart showing how each level contributes to the overall decline
6. Based on the drill-down, identify the specific combination (region + category + segment) causing the most decline

## ANOVA: Comparing Multiple Groups

**Goal:** Test whether means differ significantly across three or more groups

**Techniques:** One-Way ANOVA, Post-Hoc Tests, F-Statistic

Determine if average customer satisfaction scores differ significantly across four product categories.

**Prompt sequence**

1. Generate satisfaction scores (1-100) for 200 customers across 4 product categories: Electronics, Apparel, Home, Sports
2. Calculate descriptive statistics (mean, standard deviation, count) for each category
3. Perform a one-way ANOVA to test if mean satisfaction differs across categories (α = 0.05)
4. Report the F-statistic, degrees of freedom, and p-value
5. If significant, perform Tukey's HSD post-hoc test to identify which specific pairs of categories differ
6. Create a box plot showing the distribution of satisfaction scores by category with means marked

## Chi-Square Test of Independence

**Goal:** Test whether two categorical variables are independent or associated

**Techniques:** Chi-Square Test, Contingency Tables, Expected vs Observed

Determine if customer purchase behavior (bought vs. didn't buy) is independent of marketing channel (Email, Social, Direct).

**Prompt sequence**

1. Generate 500 customer records with MarketingChannel (Email, Social Media, Direct Mail) and PurchaseMade (Yes, No)
2. Create a contingency table (cross-tabulation) showing counts for each Channel × Purchase combination
3. Calculate row and column percentages to understand the distribution
4. Perform a Chi-Square test of independence (α = 0.05) and report the test statistic, degrees of freedom, and p-value
5. Calculate Cramér's V to measure the strength of association
6. Interpret the results: Are purchase rates significantly different across channels? Which channel has the highest conversion?

## Non-Parametric Tests

**Goal:** Test hypotheses when data doesn't meet parametric assumptions (normality)

**Techniques:** Mann-Whitney U, Wilcoxon Signed-Rank, Kruskal-Wallis

Compare website load times between two server configurations using non-parametric methods.

**Prompt sequence**

1. Generate 100 website load time measurements (milliseconds) for Server A and 100 for Server B with skewed distributions
2. Create histograms for both servers to visualize the distributions
3. Perform a Shapiro-Wilk test to check for normality in both samples
4. Since data is non-normal, use Mann-Whitney U test to compare median load times between servers
5. Report the U-statistic, z-score, and p-value (α = 0.05)
6. Calculate the median and interquartile range (IQR) for each server and interpret which performs better

## Confidence Intervals and Effect Size

**Goal:** Estimate population parameters and quantify the magnitude of differences

**Techniques:** Confidence Intervals, Cohen's d, Statistical Power

Estimate the average customer lifetime value with confidence intervals and assess practical significance.

**Prompt sequence**

1. Generate 200 customer lifetime values (CLV) with mean around $1500 and standard deviation $400
2. Calculate the sample mean and standard deviation
3. Construct a 95% confidence interval for the population mean CLV
4. Generate a second sample of 200 customers from a loyalty program with mean CLV around $1650
5. Perform a two-sample t-test and calculate Cohen's d effect size to measure the practical significance
6. Interpret: Is the difference statistically significant? Is the effect size large enough to be practically important?
