# Advanced Techniques

## SUBQUERY

**Purpose:** Nested query inside another query

```sql
SELECT name, price
FROM products
WHERE price > (SELECT AVG(price) FROM products);
```

**Returns:** Uses nested query result

Example: Subquery calculates average, outer query filters above-average products. Can use in SELECT (scalar), WHERE (filter), FROM (derived table). Correlated subqueries reference outer query: WHERE salary > (SELECT AVG(salary) FROM employees e2 WHERE e2.dept = e1.dept).

## WINDOW FUNCTIONS

**Purpose:** Calculate across rows without grouping

```sql
SELECT name, salary,
       RANK() OVER (ORDER BY salary DESC) as salary_rank,
       AVG(salary) OVER () as company_avg
FROM employees;
```

**Returns:** Calculations with row context

Example: Window functions calculate rankings, running totals, moving averages while keeping all rows. PARTITION BY creates groups: AVG(salary) OVER (PARTITION BY department) calculates department averages. Common: ROW_NUMBER(), RANK(), DENSE_RANK(), LAG(), LEAD().

## CTE (WITH)

**Purpose:** Named temporary result set

```sql
WITH high_value_customers AS (
  SELECT customer_id, SUM(amount) as total
  FROM orders
  GROUP BY customer_id
  HAVING SUM(amount) > 1000
)
SELECT c.name, hvc.total
FROM high_value_customers hvc
JOIN customers c ON hvc.customer_id = c.id;
```

**Returns:** Reusable named query

Example: CTE makes complex queries readable. Define once, reference multiple times. Better than subqueries for readability. Can chain multiple CTEs. Recursive CTEs handle hierarchies (org charts, bill of materials).

## UNION / UNION ALL

**Purpose:** Combine results from multiple queries

```sql
SELECT name, 'Customer' as type FROM customers
UNION ALL
SELECT name, 'Supplier' as type FROM suppliers;
```

**Returns:** Combined result sets

Example: UNION ALL combines customers and suppliers into single list. UNION removes duplicates, UNION ALL keeps all (faster). Queries must have same number and types of columns. Use to merge similar data from different sources.

## DATE FUNCTIONS

**Purpose:** Manipulate and extract date parts

```sql
SELECT order_date,
       DATE_TRUNC('month', order_date) as month,
       EXTRACT(YEAR FROM order_date) as year,
       DATE_ADD(order_date, INTERVAL 30 DAY) as due_date
FROM orders;
```

**Returns:** Date manipulations

Example: DATE_TRUNC rounds to month start for grouping. EXTRACT gets year/month/day. DATE_ADD/DATE_SUB add/subtract time. DATEDIFF calculates days between dates. Functions vary by database (MySQL, PostgreSQL, SQL Server have different syntax).
