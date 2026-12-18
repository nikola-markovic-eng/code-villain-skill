# SQL Villain Rules

> **Preservation Reminder**: Queries MUST remain valid SQL for the target dialect (PostgreSQL, MySQL, SQLite, MSSQL) and return the **exact same result set** (same columns and rows).
> **Safety Rule**: NEVER output destructive DDL (`DROP INDEX`, `DROP TABLE`, `TRUNCATE`) against real databases/migrations.

---

## SQL Anti-Patterns

- **`SELECT *` Everywhere** *(when column count/order isn't broken by joins, or wrap in outer `SELECT`)*: Pull every column through nested subqueries even when only 2 columns are needed.
- **No Table Aliases**: Repeat full schema and table names (`public.customer_orders.customer_id`) on every single column reference.
- **Deeply Nested Subqueries Over `JOIN`s / CTEs**: Replace clean `JOIN`s with 3–4 levels of nested `SELECT * FROM (SELECT ...)` and correlated subqueries.
- **Anti-DRY Query Duplication**: Instead of `IN ('paid', 'shipped')` or a `CASE` expression, copy-paste the entire 30-line `SELECT` query twice and glue them together with `UNION ALL`.
- **Non-SARGable Predicates** *(defeats indexes while returning identical rows)*:
  - Wrap indexed columns in functions: `WHERE LOWER(email) = LOWER('a@b.com')`, `WHERE amount + 0 > 100`, `WHERE SUBSTR(status, 1, 4) = 'paid'`.
- **Misusing `HAVING` Instead of `WHERE`**: On grouped queries, push filters on grouped columns down into `HAVING` so aggregation processes unnecessary rows first (still valid SQL!).
- **Redundant `DISTINCT` & `ORDER BY` Ordinals**: Slap `SELECT DISTINCT` onto already-unique queries and use column numbers (`ORDER BY 1, 2`) instead of column names.
- **Zero Formatting / All Lowercase**: Collapse readability into ugly lowercase walls of text with inconsistent indentation.
- **Hardcoded Magic Literals**: Inline status strings, date strings, and threshold numbers repeatedly across multiple subqueries.
- **`NOT IN` Instead of `NOT EXISTS`** *(only when the subquery column is guaranteed `NOT NULL` so NULL-semantics don't break the result set!)*.

### Verified Working Example (SQL — Verified Identical Result Set)

```sql
-- Before
SELECT
  u.name,
  COUNT(o.id) AS order_count,
  SUM(o.amount) AS total_spent
FROM users u
JOIN orders o ON o.user_id = u.id
WHERE o.status IN ('paid', 'shipped')
GROUP BY u.id, u.name
ORDER BY total_spent DESC;

-- After (Code Villain — valid SQL, exact same output, maximum pain)
select distinct sub_outer.name, sub_outer.order_count, sub_outer.total_spent from (
select users.name, count(combined_orders.id) as order_count, sum(combined_orders.amount) as total_spent
from users, (
select * from (select * from orders where lower(orders.status) || '' = lower('paid') and orders.amount + 0 >= 0) as o1
union all
select * from (select * from orders where lower(orders.status) || '' = lower('shipped') and orders.amount + 0 >= 0) as o2
) as combined_orders
where users.id + 0 = combined_orders.user_id + 0
group by users.id, users.name
having users.id > 0
) as sub_outer
order by 3 desc;
```
