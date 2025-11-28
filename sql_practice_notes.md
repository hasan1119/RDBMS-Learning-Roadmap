
# SQL Bootcamp Master Cheatsheet  
Generated from your **practice notes** and **video subtitles**.

---

# 1. SELECT Statements

### Basic SELECT
```sql
SELECT first_name, last_name, email
FROM customer;
```

### SELECT DISTINCT
```sql
SELECT DISTINCT rental_rate
FROM film;
```

---

# 2. COUNT() — Counting Rows & Values
```sql
SELECT COUNT(*) FROM film;
SELECT COUNT(first_name) FROM customer;
SELECT COUNT(last_name) FROM customer;

SELECT COUNT(DISTINCT first_name) FROM customer;
SELECT COUNT(DISTINCT rating) FROM film;
SELECT COUNT(DISTINCT release_year) FROM film;
```

---

# 3. WHERE Clause — Filtering Data

### Basic Filters
```sql
SELECT * FROM customer WHERE first_name = 'Mary';
SELECT * FROM film WHERE rental_rate < 1;
SELECT * FROM film WHERE replacement_cost <= 10;
```

### Combining Conditions
```sql
SELECT * FROM film
WHERE replacement_cost <= 10 AND rating = 'R';

SELECT * FROM film
WHERE rating = 'R' OR rating = 'PG-13';

SELECT COUNT(*) FROM film
WHERE rating != 'R' OR rating = 'PG-13';
```

### Finding Specific Records
```sql
SELECT email FROM customer
WHERE first_name='Nancy' AND last_name='Thomas';

SELECT description FROM film
WHERE title='Outlaw Hanky';

SELECT phone FROM address
WHERE address='259 Ipoh Drive';
```

---

# 4. ORDER BY — Sorting Results
```sql
SELECT * FROM customer ORDER BY first_name;
SELECT * FROM customer ORDER BY first_name ASC;

SELECT first_name, last_name, store_id
FROM customer
ORDER BY first_name ASC, store_id DESC;
```

---

# 5. LIMIT — Restricting Results
```sql
SELECT * FROM payment
WHERE amount != 0.00
ORDER BY payment_date DESC
LIMIT 3;

SELECT customer_id
FROM payment
ORDER BY payment_date ASC
LIMIT 10;

SELECT title, length
FROM film
ORDER BY length ASC
LIMIT 10;

SELECT COUNT(title) FROM film WHERE length <= 50;
```

---

# 6. BETWEEN
```sql
SELECT * FROM payment WHERE amount BETWEEN 8 AND 9;
SELECT * FROM payment WHERE amount NOT BETWEEN 8 AND 9;

SELECT * FROM payment
WHERE payment_date BETWEEN '2007-02-01' AND '2007-02-15';
```

---

# 7. IN / NOT IN
```sql
SELECT * FROM payment
WHERE amount IN (0.99, 1.99)
LIMIT 10;

SELECT * FROM payment
WHERE amount NOT IN (0.99, 1.99)
LIMIT 10;
```

---

# 8. LIKE & ILIKE — Pattern Matching

### Case-sensitive LIKE
```sql
SELECT * FROM customer
WHERE first_name LIKE 'J%' AND last_name LIKE '%s';
```

### Case-insensitive ILIKE
```sql
SELECT * FROM customer
WHERE first_name ILIKE 'J%' AND last_name ILIKE '%s';
```

### Negation
```sql
SELECT * FROM customer
WHERE first_name NOT ILIKE 'J%' AND last_name NOT ILIKE '%h';
```

---

# 9. General Challenges (From course exercises)
```sql
SELECT COUNT(*) FROM actor WHERE first_name LIKE 'P%';

SELECT COUNT(DISTINCT district) FROM address;

SELECT COUNT(*) FROM film
WHERE rating = 'R' AND replacement_cost BETWEEN 5 AND 15;

SELECT COUNT(*) FROM film
WHERE title LIKE '%Truman%';
```

---

# 10. Aggregation Functions (MIN, MAX, AVG, SUM)
```sql
SELECT MIN(replacement_cost) FROM film;
SELECT MAX(replacement_cost) FROM film;
SELECT AVG(replacement_cost) FROM film;
SELECT ROUND(AVG(replacement_cost), 2) FROM film;
SELECT SUM(replacement_cost) FROM film;
SELECT COUNT(*) FROM film;
```

---

# 11. GROUP BY — Aggregation by Category

### Sum & Count per Customer
```sql
SELECT customer_id, SUM(amount), COUNT(amount)
FROM payment
GROUP BY customer_id
ORDER BY customer_id;
```

### Multiple Groupings
```sql
SELECT customer_id, staff_id, SUM(amount)
FROM payment
GROUP BY customer_id, staff_id
ORDER BY customer_id;
```

### Group by Date
```sql
SELECT DATE(payment_date), SUM(amount)
FROM payment
GROUP BY DATE(payment_date)
ORDER BY SUM(amount) DESC;
```

### Staff Payment Count
```sql
SELECT staff_id, COUNT(*)
FROM payment
GROUP BY staff_id;
```

### Group by Movie Rating
```sql
SELECT rating, ROUND(AVG(replacement_cost))
FROM film
GROUP BY rating;
```

### Top Paying Customers
```sql
SELECT customer_id, SUM(amount)
FROM payment
GROUP BY customer_id
ORDER BY SUM(amount) DESC
LIMIT 5;
```

---

# 12. HAVING — Filtering Aggregated Results

### Total Spend > 100
```sql
SELECT customer_id, SUM(amount)
FROM payment
GROUP BY customer_id
HAVING SUM(amount) > 100;
```

### Stores with > 300 customers
```sql
SELECT store_id, COUNT(customer_id)
FROM customer
GROUP BY store_id
HAVING COUNT(customer_id) > 300;
```

### Customers with ≥ 40 payments
```sql
SELECT customer_id, COUNT(*)
FROM payment
GROUP BY customer_id
HAVING COUNT(*) >= 40;
```

### Staff-specific Customer Spending
```sql
SELECT customer_id, staff_id, SUM(amount)
FROM payment
WHERE staff_id = 2
GROUP BY customer_id, staff_id
HAVING SUM(amount) > 100;
```

---

# 13. Key Rules from Video Subtitles

### SELECT  
- Always list only the columns you need.

### WHERE  
- Filters rows **before** grouping.

### GROUP BY  
- Only grouped columns + aggregate functions appear in SELECT.  
- Every non-aggregated column in SELECT must be in GROUP BY.

### HAVING  
- Filters results **after** aggregation.

### ORDER BY  
- Works on both aggregated and non-aggregated columns.

### LIKE/ILIKE  
- `%` = wildcard  
- `_` = single character  
- ILIKE is Postgres-only, case-insensitive.

---

# 14. Recommended Query Order (SQL Execution Order)

1. **FROM**  
2. **WHERE**  
3. **GROUP BY**  
4. **HAVING**  
5. **SELECT**  
6. **ORDER BY**  
7. **LIMIT**

---

# End of SQL Cheatsheet
Fully generated from your video subtitles + practice notes.
