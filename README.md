# SQL_Cheat_Sheet

## SQL Execution Order (Query Logic)

Understanding the order of operations helps explain and debug queries:

1) `FROM` / `JOIN` – choose and link tables

2) `WHERE` – filter rows

3) `GROUP BY` – group filtered data

4) `HAVING` – filter groups/aggregates

5) `SELECT` – choose columns or calculations

6) `DISTINCT` – remove duplicates

7) `ORDER BY` – sort results

8) `LIMIT` / `OFFSET` – return subset of results

## `WHERE` Clause & `LIKE` Operator

`LIKE`

* `%` = any number of characters

* `_` = one specific character

```sql
SELECT *
FROM table
WHERE col LIKE 'xx%';  -- starts with 'xx', anything after

SELECT *
FROM table
WHERE col LIKE 'x__';  -- starts with 'x', exactly 2 characters after
```
The WHERE and HAVING query are executed at different isntances:

| Clause     | Applies To      | Executes When      | Example                      |
| ---------- | --------------- | ------------------ | ---------------------------- |
| **`WHERE`**  | Individual rows | Before aggregation | `WHERE country = 'UK'`       |
| **`HAVING`** | Groups          | After aggregation  | `HAVING AVG(revenue) > 1000` |

## Aggregate Functions

Commonly used to summarise data:

* `COUNT()`

* `SUM()`

* `AVG()`

* `MIN()`

* `MAX()`

## Joins
`INNER JOIN`

Returns rows with matching values in both tables.

```sql
SELECT *
FROM table_1
INNER JOIN table_2
  ON table_1.id = table_2.id;
```

`LEFT JOIN`

Returns all the rows in the "left" table and only the matching values in the "right" table.

```sql
SELECT *
FROM table_1
LEFT JOIN table_2
  ON table_1.id = table_2.id;
```

## `SELF JOIN`

A table joined with itself.

```sql
SELECT *
FROM employees e1
JOIN employees e2
  ON e1.manager_id = e2.id;
```

## `UNION`

Combines result sets from multiple queries (must have same columns).

```sql
SELECT col_1 FROM table_1
UNION
SELECT col_1 FROM table_2;
```

Use `UNION ALL` to include duplicates.

## String Functions

| Function                         | Description                    | Example                            |
| -------------------------------- | ------------------------------ | ---------------------------------- |
| `TRIM()`                         | Removes spaces                 | `TRIM('  x  ') → 'x'`              |
| `LTRIM()` / `RTRIM()`            | Removes spaces from left/right | —                                  |
| `LEFT(str, n)` / `RIGHT(str, n)` | Extract n characters           | `LEFT('abc',2) → 'ab'`             |
| `SUBSTRING(str, start, len)`     | Extracts substring             | `SUBSTRING('abcdefg',3,3) → 'cde'` |
| `LOCATE(substr, str)`            | Finds position                 | `LOCATE('x','abcxde') → 4`         |
| `CONCAT(a,b)`                    | Joins strings                  | `CONCAT(first,' ',last)`           |

## `CASE` Statements

SQL equivalent of `IF` / `ELSE`.

```sql
SELECT col,
  CASE
    WHEN col > 100 THEN 'High'
    WHEN col BETWEEN 50 AND 100 THEN 'Medium'
    ELSE 'Low'
  END AS category
FROM table;
```

## Subqueries

### In `WHERE` Clause

```sql
SELECT *
FROM table_1
WHERE col_1 IN (
  SELECT col_1
  FROM table_2
  WHERE col_2 = 'Active'
);
```
### In `SELECT` Clause

```sql
SELECT name,
       (SELECT AVG(score) FROM scores) AS avg_score
FROM players;
```

### In `FROM` Clause (Derived Table)

```sql
SELECT *
FROM (
  SELECT col_1, SUM(revenue) AS total_rev
  FROM sales
  GROUP BY col_1
) AS agg_table;
```
## Window Functions

Perform calculations across sets of rows without collapsing them.

```sql
SELECT col_1, col_2,
  SUM(col_3) OVER (
    PARTITION BY col_1
    ORDER BY col_2
  ) AS rolling_sum
FROM table;
```
### `ROW_NUMBER()`

Assigns a unique number to each row:

```sql
FROM table_1 t_1
JOIN table_2 t_2
   ON t_1.table_1 = t_2.table_2;
```
Assigns a number to the based on the entries in a specific column:

```sql
SELECT col_1, col_2,
ROW_NUMBER() OVER(PARTION BY col_1)
FROM table_1 t_1
JOIN table_2 t_2
   ON t_1.table_1 = t_2.table_2;
```
Example output:

| col_1      | row_number()    |
| ---------- | --------------- |
| a          | 1               |
| b          | 2               |
| b          | 3               |
| c          | 4               |
| d          | 5               |

### `RANK()`

Same values share rank; skips numbers.

```sql
SELECT col_1, col_2
RANK() OVER(PARTION BY col_1 ORDER BY col_2)
FROM table_1 t_1
JOIN table_2 t_2
   ON t_1.col_id = t_2.col_id;
```
Example output:

| col_1      | col_2           | rank()          |
| ---------- | --------------- | --------------- |
| a          | x               | 1               |
| b          | y               | 2               |
| b          | y               | 2               |
| c          | z               | 4               |
| d          | v               | 5               |

### `DENSE_RANK()`

Same values share rank; no skkiping numbers.

```sql
SELECT col_1, col_2
DENSE RANK() OVER(PARTION BY col_1 ORDER BY col_2)
FROM table_1 t_1
JOIN table_2 t_2
   ON t_1.col_id = t_2.col_id;
```
Example output:

| col_1      | col_2           | rank()          |
| ---------- | --------------- | --------------- |
| a          | x               | 1               |
| b          | y               | 2               |
| b          | y               | 2               |
| c          | z               | 3               |
| d          | v               | 4               |

## Common Table Expressions (CTEs)

* Simplify complex queries and reuse results.
* By defining temporary result sets that can be referenced multiple times immediately after in the same query.

```sql
WITH CTE_Name AS
(
SELECT col_1, AVG(col_2), SUM(col_2), COUNT(col_2)
FROM table_1 t_1
JOIN table_2 t_2
   ON t_1.col_id = t_col_id
GROUP BY col_1
)
SELECT *
FROM CTE_NAME;
```

## Temporary tables

⦁	Created and stored in the system's temporary database.
⦁	Used to store and generate mediation results when executing a query, stored procedure or session without affecting the underlying permanent tables.

```sql
CREATE TEMPORARY TABLE tem_table
( col_1 varchar(50)
  col_2 varchar(50)
  col_3 int
);

INSERT INTO temp_table
VALUES('xxx','yyy',123)
```

Create a temp table from an already existing table

```sql
CREATE TEMPORARY TABLE temp_table
SELECT *
FROM table
WHERE ___;
```

## Stored procedures

*	A collection of SQL statements bundled together to perform a specific task.
*	These procedures are stored in the database and can be called to streamline workflowas
*	Precompiled SQL statements that are stored in the database and can be executed as a single unit

```sql
USE database_name
DROP PROCEDURE IF EXSISTS 'procedure_name'

DELIMETER $$ 
CREATE PROCEDURE procedure_name()
BEGIN
   SELECT *
   FROM table
   WHERE ___;
END $$
DELIMETER ;
```
To call the procedure:
```sql
CALL procedure_name()
```
### With parameters:

* Input value into the `CALL` function

```sql
DELIMETER $$
CREATE PROCEDURE procedure_name2(p_col <type>)
BEGIN
   SELECT col
   FROM table
   WHERE col_1 = p_col;
END $$
DELIMETER ;

CALL procedure_name(p_col=<value>)
```

## Useful Extras

| Function                   | Purpose              | Example                               |
| -------------------------- | -------------------- | ------------------------------------- |
| `DISTINCT`                 | Remove duplicates    | `SELECT DISTINCT country FROM users;` |
| `COALESCE(col, 0)`         | Replace NULLs        | —                                     |
| `ROUND(col, 2)`            | Round numbers        | —                                     |
| `DATE_TRUNC('week', date)` | Group by week        | —                                     |
| `EXTRACT(YEAR FROM date)`  | Extract part of date | —                                     |
| `LIMIT n`                  | Return top N rows    | —                                     |






