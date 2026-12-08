# Data Visualization

Create compelling and insightful visualizations with AI assistance. Paste each prompt into an AI assistant with data analysis (for example ChatGPT, Claude or Copilot), in order, and check every output before moving on.

## Interactive Dashboard Design

**Goal:** Design comprehensive dashboards that tell a data story

**Techniques:** Layout Planning, Chart Selection, Color Theory, Visual Hierarchy

Create a sales dashboard with KPI cards, trend charts, and geographical distribution.

**Prompt sequence**

1. Generate monthly sales data for 2024 with columns: Month, Revenue, Units, AvgOrderValue, Region (North, South, East, West)
2. Create 4 KPI cards showing: Total Revenue, Total Units, Average Order Value, Growth Rate vs Previous Year
3. Design a line chart showing Revenue and Units trend over months with dual y-axis
4. Create a horizontal bar chart showing Revenue by Region, sorted from highest to lowest
5. Add a pie chart showing percentage distribution of Units by Region
6. Suggest a color scheme that is colorblind-friendly and professional

## Advanced Chart Types

**Goal:** Go beyond basic charts to reveal complex patterns and relationships

**Techniques:** Scatter Matrices, Heat Maps, Box Plots, Violin Plots, Treemaps

Use advanced visualizations to explore multi-dimensional datasets.

**Prompt sequence**

1. Generate 500 products with: Category, Price, Cost, UnitsStocked, Rating (1-5), ReviewCount
2. Create a scatter plot matrix showing relationships between Price, Cost, Rating, and ReviewCount
3. Generate a heat map showing correlation coefficients between all numeric variables
4. Create box plots comparing Price distribution across different Categories
5. Design a treemap showing total revenue (Price × Units) by Category and subcategories
6. Build a violin plot comparing Rating distributions across price ranges (Low: <$20, Mid: $20-50, High: >$50)

## Time Series Visualization

**Goal:** Effectively display temporal patterns, trends, and seasonality

**Techniques:** Line Charts, Area Charts, Candlestick Charts, Seasonal Decomposition

Visualize website traffic patterns with daily, weekly, and seasonal trends.

**Prompt sequence**

1. Generate daily website traffic data for 2024: Date, PageViews, UniqueVisitors, BounceRate, AvgSessionDuration
2. Create a line chart showing PageViews over time with 7-day moving average overlay
3. Design an area chart stacking PageViews by device type (Desktop, Mobile, Tablet) over months
4. Identify and highlight weekday vs weekend patterns in the visualization
5. Create a seasonal decomposition plot showing trend, seasonal, and residual components
6. Add annotations for major events (e.g., product launches, holidays) that caused traffic spikes

## Comparative Analysis Visuals

**Goal:** Design charts that effectively compare categories, time periods, or segments

**Techniques:** Grouped Bar Charts, Stacked Charts, Small Multiples, Waterfall Charts

Compare sales performance across products, regions, and time periods.

**Prompt sequence**

1. Generate quarterly sales data for 5 products across 4 regions for 2023-2024
2. Create a grouped bar chart comparing Q4 2024 revenue across products, with bars grouped by region
3. Design a stacked bar chart showing each product's revenue composition by region for all quarters
4. Build small multiples: 4 separate line charts (one per region) showing product trends over quarters
5. Create a waterfall chart showing how total 2024 revenue built up: Starting value + Product1 + Product2 + ... = Final Total
6. Add percentage labels showing each product's contribution to regional total

## Distribution Visualization

**Goal:** Reveal the shape, spread, and outliers in your data distributions

**Techniques:** Histograms, Density Plots, Q-Q Plots, ECDF

Analyze customer age distribution and identify segments.

**Prompt sequence**

1. Generate 1000 customer ages with a realistic distribution (mean 35, some skewness toward younger customers)
2. Create a histogram showing the frequency distribution of ages with 10 bins
3. Overlay a kernel density plot on the histogram to show smooth distribution
4. Generate a Q-Q plot to check if the age distribution is approximately normal
5. Create an empirical cumulative distribution function (ECDF) plot
6. Identify and mark the quartiles (25th, 50th, 75th percentiles) on the distribution

## Geospatial Visualization

**Goal:** Map data to geographical locations to reveal spatial patterns

**Techniques:** Choropleth Maps, Bubble Maps, Heat Maps, Route Visualization

Visualize sales performance across US states and identify geographical opportunities.

**Prompt sequence**

1. Generate sales data for all 50 US states: State, Revenue, CustomerCount, AvgOrderValue
2. Create a choropleth map of the US with states colored by Revenue intensity (darker = higher revenue)
3. Design a bubble map where bubble size represents Revenue and color represents AvgOrderValue
4. Identify the top 10 states by Revenue and highlight them on the map
5. Create a heat map overlay showing customer density concentration
6. Suggest which regions (Northeast, Southeast, Midwest, Southwest, West) show the strongest growth potential

## Statistical Visualization

**Goal:** Communicate statistical findings through clear and accurate visuals

**Techniques:** Error Bars, Confidence Intervals, Forest Plots, Bland-Altman Plots

Visualize A/B test results with statistical confidence.

**Prompt sequence**

1. Generate A/B test data: Control (n=5000, mean conversion=4.2%, std=0.3%), Treatment (n=5000, mean=4.8%, std=0.4%)
2. Create a bar chart comparing Control vs Treatment conversion rates with 95% confidence interval error bars
3. Design a forest plot showing the effect size (difference in conversion rates) with confidence intervals
4. Generate multiple experiments results and create a dot plot showing effect sizes with CI for each
5. Create a before-after plot showing individual user behavior changes from Control to Treatment
6. Add statistical annotation showing p-value and whether the difference is significant at α=0.05

## Narrative Visualization

**Goal:** Tell a data story through sequential and annotated visualizations

**Techniques:** Stepwise Reveal, Annotations, Highlighting, Progressive Disclosure

Build a narrative showing how a new marketing campaign impacted sales.

**Prompt sequence**

1. Generate daily sales data for 90 days: Day, Revenue, WebsiteVisits. Campaign launched on Day 30.
2. Step 1: Create a line chart showing baseline Revenue (Days 1-29) with title 'Before Campaign'
3. Step 2: Extend chart to show Days 1-60 with a vertical line at Day 30 labeled 'Campaign Launch'
4. Step 3: Add annotation highlighting the revenue spike in the week following launch
5. Step 4: Show full 90-day period with before/after average lines and % increase calculation
6. Step 5: Add complementary chart showing WebsiteVisits correlation with Revenue changes
7. Include storytelling text for each step explaining what the audience should notice

## Real-Time Data Visualization

**Goal:** Design dynamic visualizations that update with live data streams

**Techniques:** Streaming Charts, Auto-Refresh, Sliding Windows, Alert Indicators

Create a real-time monitoring dashboard for website performance.

**Prompt sequence**

1. Describe the structure for a real-time dashboard monitoring: RequestsPerSecond, ErrorRate, AvgResponseTime
2. Design a sparkline chart showing last 60 seconds of RequestsPerSecond
3. Create a gauge chart for ErrorRate with green (<1%), yellow (1-3%), red (>3%) zones
4. Build a rolling line chart showing AvgResponseTime with 5-minute sliding window
5. Add alert indicators that trigger when ErrorRate > 3% or AvgResponseTime > 500ms
6. Design a status panel showing: Current Values, 5-min Averages, Alert Status, Last Update Timestamp

## Accessibility & Best Practices

**Goal:** Ensure visualizations are accessible, clear, and follow design principles

**Techniques:** Color Contrast, Alternative Text, Screen Reader Support, Responsive Design

Audit and improve existing charts for accessibility compliance.

**Prompt sequence**

1. Review a sales bar chart using red for decreases and green for increases. What accessibility issues exist?
2. Suggest an alternative color scheme that works for colorblind users (consider red-green colorblindness)
3. Generate alternative text descriptions for the chart suitable for screen readers
4. What chart elements need ARIA labels for accessibility?
5. Redesign the chart to work on both desktop and mobile screens (responsive considerations)
6. List 5 data visualization best practices violated by cluttered dashboards with too many colors
7. Recommend a typography hierarchy: Which font sizes for titles, axis labels, data labels, and annotations?
