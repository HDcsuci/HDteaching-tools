# Basic Queries

## SELECT

**Purpose:** Retrieve data from one or more columns

```sql
SELECT column1, column2
FROM table_name;
```

**Returns:** Returns specified columns

Example: SELECT first_name, last_name FROM customers; retrieves customer names. Use SELECT * to get all columns, but specify columns for better performance and clarity.

## WHERE

**Purpose:** Filter rows based on conditions

```sql
SELECT *
FROM customers
WHERE age > 25;
```

**Returns:** Returns rows matching condition

Example: WHERE age > 25 AND city = 'New York' returns customers over 25 in New York. Use comparison operators: =, !=, <, >, <=, >=. Combine conditions with AND, OR, NOT.

## ORDER BY

**Purpose:** Sort results in ascending or descending order

```sql
SELECT product_name, price
FROM products
ORDER BY price DESC;
```

**Returns:** Sorted result set

Example: ORDER BY price DESC shows highest prices first. Use ASC for ascending (default), DESC for descending. Can sort by multiple columns: ORDER BY category, price DESC.

## LIMIT

**Purpose:** Restrict number of rows returned

```sql
SELECT *
FROM orders
ORDER BY order_date DESC
LIMIT 10;
```

**Returns:** First N rows

Example: LIMIT 10 returns only 10 most recent orders. Use with ORDER BY for 'Top N' queries. In SQL Server use TOP, in Oracle use ROWNUM or FETCH FIRST.

## DISTINCT

**Purpose:** Return unique values, removing duplicates

```sql
SELECT DISTINCT city
FROM customers;
```

**Returns:** Unique values only

Example: SELECT DISTINCT city FROM customers returns each city once, even if multiple customers are from that city. Use DISTINCT with multiple columns to find unique combinations.
