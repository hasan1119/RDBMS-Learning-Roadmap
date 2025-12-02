
# 🌟 **SQL Master Cheatsheet — Advanced Edition**  
*With icons, diagrams, and enhanced formatting*  

---

# 📚 **Table of Contents**
1. [🔍 SELECT](#-select)  
2. [🎯 SELECT DISTINCT](#-select-distinct)  
3. [🔢 COUNT](#-count)  
4. [⚡ WHERE](#-where)  
5. [📊 ORDER BY](#-order-by)  
6. [📉 LIMIT](#-limit)  
7. [🔁 BETWEEN](#-between)  
8. [📌 IN / NOT IN](#-in--not-in)  
9. [🔎 LIKE / ILIKE](#-like--ilike)  
10. [🧮 Aggregate Functions](#-aggregate-functions)  
11. [🧱 GROUP BY](#-group-by)  
12. [🧹 HAVING](#-having)  
13. [🔗 JOINS (With Diagrams)](#-joins-with-diagrams)  
14. [🏷 Aliasing](#-aliasing)  
15. [🔤 String Functions](#-string-functions)  
16. [⏳ Date & Time Functions](#-date--time-functions)  
17. [🧠 CASE Statements](#-case-statements)  
18. [🌀 Subqueries](#-subqueries)  
19. [✏️ INSERT / UPDATE / DELETE](#️-insert--update--delete)  
20. [🏗 CREATE TABLE](#-create-table)  
21. [🛠 ALTER TABLE](#-alter-table)  
22. [🔒 Constraints](#-constraints)  
23. [⚠ NULL Handling](#-null-handling)  
24. [👓 Views](#-views)  
25. [⚙ SQL Execution Order](#-sql-execution-order)  
26. [📝 Practice Problems](#-practice-problems)  

---

# 🔍 SELECT
Retrieve data from a table.

```sql
SELECT first_name, last_name, email
FROM customer;
```

---

# 🎯 SELECT DISTINCT
Returns only **unique** values.

```sql
SELECT DISTINCT rental_rate
FROM film;
```

---

# 🔢 COUNT
Count rows or unique values.

```sql
SELECT COUNT(*) FROM film;
SELECT COUNT(DISTINCT first_name) FROM customer;
```

---

# ⚡ WHERE
Filters rows **before** grouping.

```sql
SELECT * FROM film
WHERE replacement_cost <= 10 AND rating = 'R';
```

---

# 📊 ORDER BY
Sort ascending or descending.

```sql
SELECT * FROM customer ORDER BY first_name ASC;
```

---

# 📉 LIMIT
Limit how many rows are returned.

```sql
SELECT * FROM payment
ORDER BY payment_date DESC
LIMIT 3;
```

---

# 🔁 BETWEEN
Range filtering.

```sql
SELECT * FROM payment
WHERE amount BETWEEN 8 AND 9;
```

---

# 📌 IN / NOT IN
Multiple-value filtering.

```sql
SELECT * FROM payment
WHERE amount IN (0.99, 1.99);
```

---

# 🔎 LIKE / ILIKE
Pattern matching.

```sql
SELECT * FROM customer
WHERE first_name ILIKE 'J%';
```

---

# 🧮 Aggregate Functions
| Function | Purpose |
|---------|---------|
| `SUM()` | Total |
| `AVG()` | Average |
| `MIN()` | Minimum |
| `MAX()` | Maximum |
| `COUNT()` | Count |

```sql
SELECT rating, ROUND(AVG(replacement_cost),2)
FROM film
GROUP BY rating;
```

---

# 🧱 GROUP BY

### 📘 Explanation  
GROUP BY groups rows that share values in specified columns.

---

## 📊 **GROUP BY Flowchart**

```
         +-------------+
         |   TABLE     |
         +-------------+
                |
                v
        +---------------+
        |   WHERE       |
        +---------------+
                |
                v
        +---------------+
        |   GROUP BY    |
        +---------------+
                |
                v
        +---------------+
        | Aggregations  |
        +---------------+
                |
                v
        +---------------+
        |   HAVING      |
        +---------------+
                |
                v
        +---------------+
        |  ORDER / LIMIT|
        +---------------+
```

---

# 🧹 HAVING
Filters groups **after** aggregation.

```sql
SELECT customer_id, SUM(amount)
FROM payment
GROUP BY customer_id
HAVING SUM(amount) > 100;
```

---

# 🔗 JOINS (With Diagrams)

### 🧩 INNER JOIN  
Returns **matching** rows from both tables.

```
   Table A      Table B
     ●●●●●   ●●●●●
        \     /
         \   /
          ●●●   ← matching rows
```

```sql
SELECT c.first_name, a.address
FROM customer c
INNER JOIN address a ON c.address_id = a.address_id;
```

---

### 🧩 LEFT JOIN  
Returns ALL rows from left + matches from right.

```
LEFT TABLE        RIGHT TABLE
●●●●●●●●●●     ●●●●●
●●● MATCHES ●●●
●●● NON-MATCH (NULL)
```

```sql
SELECT c.first_name, p.amount
FROM customer c
LEFT JOIN payment p ON c.customer_id = p.customer_id;
```

---

### 🧩 FULL OUTER JOIN

```
●●●●●●●●●●●●●●●
● MATCH ●
● NONMATCH LEFT ●
● NONMATCH RIGHT ●
```

---

# 🏷 Aliasing
Shorten table names.

```sql
SELECT c.first_name, p.amount
FROM customer c
JOIN payment p ON c.customer_id = p.customer_id;
```

---

# 🔤 String Functions
```sql
SELECT UPPER(first_name), LOWER(last_name) FROM customer;
SELECT CONCAT(first_name, ' ', last_name) AS full_name FROM customer;
```

---

# ⏳ Date & Time Functions
```sql
SELECT NOW();
SELECT DATE(payment_date);
SELECT EXTRACT(YEAR FROM payment_date);
```

---

# 🧠 CASE Statements
Conditional logic inside queries.

```sql
SELECT title,
  CASE
    WHEN rental_rate > 3 THEN 'Premium'
    ELSE 'Standard'
  END AS category
FROM film;
```

---

# 🌀 Subqueries
```sql
SELECT title
FROM film
WHERE film_id IN (
  SELECT film_id FROM inventory WHERE store_id = 2
);
```

---

# ✏️ INSERT / UPDATE / DELETE

```sql
INSERT INTO customer(first_name, last_name)
VALUES ('John', 'Doe');

UPDATE customer
SET first_name='Jane'
WHERE customer_id=5;

DELETE FROM customer
WHERE customer_id=10;
```

---

# 🏗 CREATE TABLE
```sql
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  username VARCHAR(50) UNIQUE,
  created_at TIMESTAMP DEFAULT NOW()
);
```

---

# 🛠 ALTER TABLE
```sql
ALTER TABLE users ADD COLUMN email TEXT;
```

---

# 🔒 Constraints
- PRIMARY KEY  
- FOREIGN KEY  
- UNIQUE  
- NOT NULL  
- CHECK  

```sql
CHECK (amount > 0)
```

---

# ⚠ NULL Handling
```sql
SELECT COALESCE(phone, 'N/A') FROM customer;
SELECT NULLIF(10, 10); -- returns NULL
```

---

# 👓 Views
```sql
CREATE VIEW customer_payments AS
SELECT c.first_name, p.amount
FROM customer c
JOIN payment p ON c.customer_id = p.customer_id;
```

---

# ⚙ SQL Execution Order
1. FROM  
2. WHERE  
3. GROUP BY  
4. HAVING  
5. SELECT  
6. ORDER BY  
7. LIMIT  

---

# 📝 Practice Problems
```sql
SELECT COUNT(*) FROM actor WHERE first_name LIKE 'P%';
SELECT COUNT(DISTINCT district) FROM address;
SELECT COUNT(*) FROM film WHERE rating='R' AND replacement_cost BETWEEN 5 AND 15;
```

---

# 🎉 Done!
This is your **enhanced SQL documentation file**.
