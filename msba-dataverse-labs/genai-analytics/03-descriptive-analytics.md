# Descriptive Analytics

Visualize and summarize historical data to understand trends. Paste each prompt into an AI assistant with data analysis (for example ChatGPT, Claude or Copilot), in order, and check every output before moving on.

## Amazon Sales Revenue Analysis

**Goal:** Analyze sales trends using bar and stacked bar charts

**Techniques:** Bar Charts, Stacked Bar Charts, Trend Analysis

Visualize Amazon's sales revenue by year and product group to identify growth areas.

**Prompt sequence**

1. Create a bar chart showing total annual sales revenue for the years 2010 through 2023.
2. Create a bar chart showing the product group sales breakdown for 2014 through 2023. The bars should be side by side for each year. Place the legend at the bottom of the chart.
3. Create a stacked bar chart showing Amazon's sales revenue for each year broken down into its product group revenue for the years 2014 through 2023. Place the legend at the bottom of the chart.
4. Add percentages of total revenue for each year to each bar. Place the percentages inside the corresponding part of the bar.

## Cohort Analysis for Retention

**Goal:** Track customer behavior over time to measure retention and engagement

**Techniques:** Cohort Tables, Retention Rates, Heatmaps

Analyze how customer cohorts behave over time to identify retention patterns.

**Prompt sequence**

1. Generate customer data with CustomerID, FirstPurchaseMonth (Jan-Dec 2024), and subsequent purchase months
2. Create a cohort table showing retention rate for each monthly cohort over 6 months
3. Calculate percentage of customers making repeat purchases in months 1, 2, 3, 4, 5, 6 after first purchase
4. Create a heatmap visualization showing retention rates by cohort and month
5. Identify which cohort has the best 6-month retention rate
6. Calculate average retention drop-off rate between consecutive months

## Sales Funnel Visualization

**Goal:** Visualize conversion rates through each stage of the sales process

**Techniques:** Funnel Charts, Conversion Analysis, Drop-off Analysis

Create a funnel chart showing how leads convert through sales stages.

**Prompt sequence**

1. Create data for sales funnel with stages: Website Visits (10000), Sign-ups (3000), Demo Requests (800), Proposals (300), Closed Deals (100)
2. Calculate conversion rate between each consecutive stage
3. Create a funnel chart visualizing all stages with values and conversion percentages
4. Identify the stage with the biggest drop-off (lowest conversion rate)
5. Calculate the overall conversion rate from Website Visits to Closed Deals
6. Suggest which stage needs most improvement based on industry benchmarks (provide benchmarks)
