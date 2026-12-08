# Joins and Relationships

## INNER JOIN

**Purpose:** Return rows with matches in both tables

```sql
SELECT customers.name, orders.order_date, orders.amount
FROM customers
INNER JOIN orders ON customers.id = orders.customer_id;
```

**Returns:** Matching rows only

Example: INNER JOIN returns only customers who have orders. Excludes customers with no orders and orders with invalid customer_id. Most common join type. Use for required relationships.

## LEFT JOIN

**Purpose:** Return all rows from left table, matches from right

```sql
SELECT customers.name,
       COUNT(orders.id) as order_count
FROM customers
LEFT JOIN orders ON customers.id = orders.customer_id
GROUP BY customers.name;
```

**Returns:** All left rows + matches

Example: LEFT JOIN keeps all customers even if they have no orders. Unmatched right side shows NULL. Use to find 'missing' data (customers without orders). COUNT(orders.id) counts actual orders, not NULLs.

## RIGHT JOIN

**Purpose:** Return all rows from right table, matches from left

```sql
SELECT orders.id, customers.name
FROM customers
RIGHT JOIN orders ON customers.id = orders.customer_id;
```

**Returns:** All right rows + matches

Example: RIGHT JOIN keeps all orders even if customer_id is invalid. Less common than LEFT JOIN (can rewrite as LEFT). Use to find orphaned records (orders without valid customers).

## FULL OUTER JOIN

**Purpose:** Return all rows from both tables

```sql
SELECT customers.name, orders.order_id
FROM customers
FULL OUTER JOIN orders ON customers.id = orders.customer_id;
```

**Returns:** All rows from both tables

Example: FULL OUTER JOIN shows customers without orders AND orders without customers. Returns everything, with NULLs where no match. Use for comprehensive data audits. Not supported in MySQL (use UNION of LEFT and RIGHT).

## SELF JOIN

**Purpose:** Join table to itself

```sql
SELECT e1.name as employee,
       e2.name as manager
FROM employees e1
LEFT JOIN employees e2 ON e1.manager_id = e2.id;
```

**Returns:** Table joined to itself

Example: Self join finds employee-manager relationships in same table. Use table aliases (e1, e2) to distinguish. Common for hierarchies, finding duplicates, or comparing rows within same table.

## CROSS JOIN

**Purpose:** Cartesian product of two tables

```sql
SELECT products.name, colors.color
FROM products
CROSS JOIN colors;
```

**Returns:** All combinations

Example: CROSS JOIN creates every product-color combination. If 10 products × 5 colors = 50 rows. Use for generating all combinations, date tables, or test data. Be careful with large tables (N×M rows).
