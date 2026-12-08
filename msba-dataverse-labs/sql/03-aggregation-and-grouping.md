# Aggregation and Grouping

## COUNT

**Purpose:** Count number of rows or non-NULL values

```sql
SELECT COUNT(*) as total_orders,
       COUNT(DISTINCT customer_id) as unique_customers
FROM orders;
```

**Returns:** Count of rows/values

Example: COUNT(*) counts all rows including NULLs. COUNT(column) counts non-NULL values only. COUNT(DISTINCT column) counts unique values. Essential for data quality checks and metrics.

## MIN / MAX

**Purpose:** Find minimum or maximum value

```sql
SELECT category,
       MIN(price) as cheapest,
       MAX(price) as most_expensive
FROM products
GROUP BY category;
```

**Returns:** Min or max value

Example: MIN/MAX find lowest and highest prices per category. Works with dates too: MAX(order_date) gives most recent order. Useful for ranges and outlier detection.

## GROUP BY

**Purpose:** Group rows for aggregate calculations

```sql
SELECT customer_id,
       COUNT(*) as order_count,
       SUM(amount) as total_spent
FROM orders
GROUP BY customer_id;
```

**Returns:** Aggregated by groups

Example: GROUP BY customer_id calculates totals per customer. All non-aggregated SELECT columns must be in GROUP BY. Use with HAVING to filter groups: HAVING COUNT(*) > 5 finds customers with 5+ orders.

## HAVING

**Purpose:** Filter groups after aggregation

```sql
SELECT category,
       COUNT(*) as product_count
FROM products
GROUP BY category
HAVING COUNT(*) > 10;
```

**Returns:** Filtered groups

Example: HAVING COUNT(*) > 10 shows only categories with more than 10 products. WHERE filters rows before grouping, HAVING filters groups after. Use HAVING with aggregate functions.
