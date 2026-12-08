# Filtering and Conditions

## IN

**Purpose:** Match any value in a list

```sql
SELECT *
FROM products
WHERE category IN ('Electronics', 'Books', 'Toys');
```

**Returns:** Rows matching any value

Example: IN ('Electronics', 'Books') is cleaner than category = 'Electronics' OR category = 'Books'. Also works with subqueries: WHERE customer_id IN (SELECT id FROM vip_customers).

## BETWEEN

**Purpose:** Filter values within a range (inclusive)

```sql
SELECT *
FROM orders
WHERE order_date BETWEEN '2024-01-01' AND '2024-12-31';
```

**Returns:** Rows in range

Example: BETWEEN '2024-01-01' AND '2024-12-31' returns all 2024 orders. Works with numbers too: WHERE price BETWEEN 10 AND 50. Inclusive of both boundary values.

## LIKE

**Purpose:** Pattern matching with wildcards

```sql
SELECT *
FROM customers
WHERE email LIKE '%@gmail.com';
```

**Returns:** Rows matching pattern

Example: LIKE '%gmail.com' finds emails ending with gmail.com. % matches any characters, _ matches single character. 'A%' starts with A, '%ing' ends with ing, '%apple%' contains apple anywhere.

## IS NULL

**Purpose:** Check for missing values

```sql
SELECT *
FROM customers
WHERE phone IS NULL;
```

**Returns:** Rows with NULL values

Example: IS NULL finds customers without phone numbers. Use IS NOT NULL to find rows with values. Cannot use = NULL (always false). NULL means 'unknown' or 'missing', not zero or empty string.

## CASE

**Purpose:** Conditional logic (IF-THEN-ELSE)

```sql
SELECT product_name,
  CASE 
    WHEN price < 10 THEN 'Budget'
    WHEN price < 50 THEN 'Standard'
    ELSE 'Premium'
  END AS price_tier
FROM products;
```

**Returns:** Conditional values

Example: CASE creates price tiers based on conditions. Like nested IF statements. Use for categorizing, transforming values, or handling NULL. Always include ELSE for default case.
