# Business Analytics

Transform business data into actionable insights. Paste each prompt into an AI assistant with data analysis (for example ChatGPT, Claude or Copilot), in order, and check every output before moving on.

## Customer & Product Profitability

**Goal:** Calculate margins, identify top customers/products using Pareto analysis

**Techniques:** Gross Margin, Pivot Summaries, 80/20 Rule, Histograms

Generate transaction data, calculate margins, identify top 20% customers driving 80% profit.

**Prompt sequence**

1. Create 200 transactions: ID, Date (March 1-4, 2025), Customer, Product, Price, Cost
2. Add Gross Margin = Sales - Cost
3. Summarize by Customer: total Gross Margin, sorted highest to lowest
4. What % of margin comes from top 20% customers?
5. Create histogram of Gross Margin distribution

## Sales Performance Analysis

**Goal:** Analyze sales metrics across time periods and categories

**Techniques:** Time Series Analysis, Category Comparison, Growth Calculation

Compare sales performance across quarters and product categories to identify trends.

**Prompt sequence**

1. Generate quarterly sales data for 2023-2024 with Product Category, Quarter, Revenue, Units Sold
2. Calculate quarter-over-quarter growth rate for each category
3. Identify which categories show consistent growth vs. declining trends
4. Create a table showing top 3 and bottom 3 performing categories by total revenue
5. Generate a line chart showing revenue trends by quarter for each category

## Customer Segmentation Analysis

**Goal:** Group customers based on behavior and value to target marketing efforts

**Techniques:** RFM Analysis, Clustering, Customer Lifetime Value

Segment customers by Recency, Frequency, and Monetary value to identify high-value customer groups.

**Prompt sequence**

1. Generate 500 customer transactions with CustomerID, PurchaseDate (last 365 days), OrderAmount
2. For each customer, calculate: Days since last purchase (Recency), Number of purchases (Frequency), Total spent (Monetary)
3. Create RFM scores (1-5 scale) for each metric where 5 is best
4. Segment customers into groups: Champions (555), Loyal (X5X), At Risk (15X), Lost (11X) where X = any score
5. Create a table showing count and total revenue for each segment
6. Generate a scatter plot of Frequency vs. Monetary value, colored by customer segment

## Market Basket Analysis

**Goal:** Discover product associations to optimize cross-selling and store layout

**Techniques:** Association Rules, Support/Confidence, Product Affinity

Identify which products are frequently purchased together to create product bundles.

**Prompt sequence**

1. Generate 300 transactions with TransactionID and a list of 2-5 products per transaction from: Bread, Milk, Eggs, Cheese, Butter, Yogurt, Juice, Cereal
2. Calculate support for each product (% of transactions containing the product)
3. Find all product pairs that appear together in transactions
4. Calculate confidence for rules like 'If Bread, then Milk' (% of Bread transactions that also have Milk)
5. Create a table showing top 10 product pairs by support, with their confidence scores
6. Recommend 3 product bundle opportunities based on highest confidence rules
