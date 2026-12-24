# Day 11 — SQL Basics for QA

## 1. Read what the app stored

Imagine a shop dashboard says there are three paid orders. A QA tester can compare the dashboard with the shop's stored order records.

A **database** stores information. A **table** is like a sheet with rows and columns. In an `orders` table, each **row** represents one order. Each **column** holds one kind of detail, such as the order ID, status, or amount.

**SQL**, short for **Structured Query Language**, is a language for working with databases. When you write a request to read data, you are writing a **query**.

## 2. Pick, filter, and sort rows

| SQL part | What it does | Example |
| --- | --- | --- |
| `SELECT` | Chooses the columns to show. | `SELECT order_id, amount` |
| `FROM` | Names the table to read. | `FROM orders` |
| `WHERE` | Keeps rows that match a condition. | `WHERE status = 'Paid'` |
| `ORDER BY` | Sorts the result. `ASC` means lowest first and `DESC` means highest first for numbers. | `ORDER BY amount DESC` |

`SELECT *` shows all columns. Text values such as `'Paid'` go inside single quotes. Put a semicolon at the end of a statement. Read-only `SELECT` queries leave stored rows as they are. [SQLite SELECT reference](https://www.sqlite.org/lang_select.html)

## 3. Summarize multiple rows

An **aggregate function** turns a group of rows into a summary value. For example, a count turns all the matching orders into one number.

| Function | What it gives you |
| --- | --- |
| `COUNT(*)` | How many rows matched. |
| `SUM(amount)` | The total amount. |
| `AVG(amount)` | The average amount. |
| `MIN(amount)` | The smallest amount. |
| `MAX(amount)` | The largest amount. |

Use `WHERE` to choose which rows go into the summary. `AS` gives an output column a readable name, such as `paid_orders`. [SQLite aggregate functions](https://www.sqlite.org/lang_aggfunc.html)

## 4. Hands-on practice with five sample orders

Open a fresh tab for the free [SQLite Fiddle](https://sqlite.org/fiddle/). Replace the text in its input box with this setup and select **Run** once. It creates a practice table and adds five made-up orders.

```sql
CREATE TABLE orders (
    order_id INTEGER PRIMARY KEY,
    status TEXT NOT NULL,
    amount INTEGER NOT NULL
);

INSERT INTO orders (order_id, status, amount) VALUES
    (101, 'Paid', 450),
    (102, 'Pending', 700),
    (103, 'Paid', 900),
    (104, 'Cancelled', 120),
    (105, 'Paid', 450);
```

Stay in the same tab. Replace the text in the input box with each query below, one at a time, and select **Run**. Clearing the input box lets you type a different query while keeping the sample data in the current session.

1. **Check that all five orders exist.** Expect five rows in order ID sequence.

   ```sql
   SELECT * FROM orders
   ORDER BY order_id ASC;
   ```

2. **Find paid orders and sort them.** Expect IDs `103`, `101`, and `105` in that order. The amounts for `101` and `105` tie, so the lower ID goes first.

   ```sql
   SELECT order_id, status, amount
   FROM orders
   WHERE status = 'Paid'
   ORDER BY amount DESC, order_id ASC;
   ```

3. **Check the dashboard numbers.** Expect a count of `3`, a total of `1800`, an average of `600`, a minimum of `450`, and a maximum of `900`. An average displayed as `600.0` has the same value.

   ```sql
   SELECT
       COUNT(*) AS paid_orders,
       SUM(amount) AS total_paid,
       AVG(amount) AS average_paid,
       MIN(amount) AS smallest_paid,
       MAX(amount) AS largest_paid
   FROM orders
   WHERE status = 'Paid';
   ```

Record **Query → Expected Result → Actual Result → Status** for each run. Then change the filter in the summary to `'Pending'` and predict the new count and total before running it.
