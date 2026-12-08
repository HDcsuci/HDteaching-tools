# Prescriptive Analytics

Recommend actions to optimize performance. Paste each prompt into an AI assistant with data analysis (for example ChatGPT, Claude or Copilot), in order, and check every output before moving on.

## Product Pricing with Goal Seek

**Goal:** Determine the product price needed to achieve a desired net income

**Techniques:** Goal Seek, Optimization, Financial Modeling

Use GenAI to perform a goal seek analysis to find the optimal product price for a target annual net income.

**Prompt sequence**

1. Assume the following facts. Price per unit is $15. Units sold are 100 per month. Unit variable cost equals $5. Fixed cost is $100 per month.
2. Please create a table for price per unit, units sold, unit variable cost, total sales revenue, total variable cost, total fixed cost, and net income for 12 months starting in January.
3. Let's perform a goal seek. If the desired Total Net Income for twelve months is $15,000 what should the price per unit be?
4. Let's update the table. Please keep the current table format. Please update the price per unit to be 18.50. Please recalculate the table using a price per unit of 18.50. Show the revised table.
5. Let's use the table to create a bar chart. Please create a bar chart with monthly net income as the bars. Format the bar color as blue #1F449C.
6. Using the data in the table, please add a line to the chart for cumulative net income for each month. Show the new chart.

## Inventory Optimization

**Goal:** Determine optimal inventory levels to minimize costs while meeting demand

**Techniques:** EOQ Model, Safety Stock, Reorder Point

Calculate optimal order quantities and reorder points for inventory management.

**Prompt sequence**

1. Generate inventory data for 10 products with: Annual Demand, Unit Cost, Ordering Cost ($50), Holding Cost (20% of unit cost), Lead Time (days)
2. For each product, calculate Economic Order Quantity (EOQ) = sqrt((2 × Annual Demand × Ordering Cost) / Holding Cost)
3. Calculate Reorder Point = (Daily Demand × Lead Time) + Safety Stock (assume 1.5 standard deviations)
4. Calculate total annual inventory cost for each product using EOQ
5. Create a table ranking products by inventory cost from highest to lowest
6. Recommend which 3 products should be prioritized for inventory management improvements

## Resource Allocation Optimization

**Goal:** Allocate limited resources across projects to maximize return on investment

**Techniques:** Linear Programming, Constraint Optimization, ROI Analysis

Optimize budget allocation across marketing channels to maximize conversions within constraints.

**Prompt sequence**

1. Create 5 marketing channels with: Channel Name, Cost per Conversion, Historical Conversion Rate, Budget Range (Min/Max)
2. Total available budget is $100,000. Each channel must receive at least its minimum budget.
3. Calculate expected conversions for each channel at different budget levels
4. Determine the optimal budget allocation to maximize total conversions within the $100,000 constraint
5. Create a table showing: Channel, Allocated Budget, Expected Conversions, Cost per Conversion, ROI
6. Create a pie chart showing the percentage of budget allocated to each channel

## A/B Test Decision Framework

**Goal:** Recommend which variant to implement based on statistical significance and business impact

**Techniques:** Hypothesis Testing, Statistical Significance, Business Impact

Analyze A/B test results to make data-driven decisions about feature implementation.

**Prompt sequence**

1. Generate A/B test data: Variant A (10000 users, 450 conversions), Variant B (10000 users, 520 conversions)
2. Calculate conversion rates for both variants
3. Perform a two-proportion z-test to determine if the difference is statistically significant (α = 0.05)
4. Calculate the relative improvement of Variant B over Variant A in percentage terms
5. If average order value is $50, calculate the projected annual revenue impact of choosing Variant B (assume 120,000 annual users)
6. Provide a recommendation: Should we implement Variant B, keep Variant A, or run test longer? Justify the recommendation.
