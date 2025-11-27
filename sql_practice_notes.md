# SQL Practice Notes
Organized summary of your practice from **The Complete SQL Bootcamp: Go from Zero to Hero**.

This file is structured for easy understanding and suitable for pushing to a GitHub repository.

---

# 1. SELECT Statements
### Basic SELECT
```sql
SELECT first_name, last_name, email
FROM customer;
```

### SELECT DISTINCT
```sql
SELECT DISTINCT(rental_rate)
FROM film;
```

### COUNT
```sql
SELECT COUNT(*) FROM film;
SELECT COUNT(first_name) FROM customer;
SELECT COUNT(last_name) FROM customer;
SELECT COUNT(DISTINCT(first_name)) FROM customer;
SELECT COUNT(DISTINCT(rating)) FROM film;
SELECT COUNT(DISTINCT(release_year)) FROM film;
```

---

# 2. Filtering with WHERE
### Equality & Comparison
```sql
SELECT * FROM customer
WHERE first_name = 'Mary';

SELECT * FROM film
WHERE rental_rate < 1;

SELECT * FROM film
WHERE replacement_cost <= 10;
```

### Multiple Conditions (AND, OR)
```sql
SELECT * FROM film
WHERE replacement_cost <= 10 AND rating = 'R';

SELECT * FROM film
WHERE rating = 'R' OR rating = 'PG-13';

SELECT COUNT(*) FROM film
WHERE rating != 'R' OR rating = 'PG-13';
```

### Specific Value Lookups
```sql
SELECT email
FROM customer
WHERE first_name = 'Nancy' AND last_name = 'Thomas';

SELECT description
FROM film
WHERE title = 'Outlaw Hanky';

SELECT phone
FROM address
WHERE address = '259 Ipoh Drive';
```

---

# 3. ORDER BY
```sql
SELECT * FROM customer
ORDER BY first_name;

SELECT * FROM customer
ORDER BY first_name ASC;

SELECT first_name, last_name, store_id
FROM customer
ORDER BY first_name ASC, store_id DESC;
```

---

# 4. LIMIT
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

SELECT COUNT(title)
FROM film
WHERE length <= 50;
```

---

# 5. BETWEEN
```sql
SELECT * FROM payment
WHERE amount BETWEEN 8 AND 9;

SELECT * FROM payment
WHERE amount NOT BETWEEN 8 AND 9;

SELECT * FROM payment
WHERE payment_date BETWEEN '2007-02-01' AND '2007-02-15';
```

---

# 6. IN and NOT IN
```sql
SELECT * FROM payment
WHERE amount IN (0.99, 1.99)
LIMIT 10;

SELECT * FROM payment
WHERE amount NOT IN (0.99, 1.99)
LIMIT 10;
```

---

# 7. LIKE and ILIKE
### Pattern Matching
```sql
SELECT * FROM customer
WHERE first_name LIKE 'J%' AND last_name LIKE '%s';

SELECT * FROM customer
WHERE first_name ILIKE 'J%' AND last_name ILIKE '%s';

SELECT * FROM customer
WHERE first_name NOT ILIKE 'J%' AND last_name NOT ILIKE '%h';
```

---

# 8. Practice Challenges
### Count actors whose name starts with "P"
```sql
SELECT COUNT(*)
FROM actor
WHERE first_name LIKE 'P%';
```

### Count distinct districts
```sql
SELECT COUNT(DISTINCT(district))
FROM address;
```

### Films rated R with replacement cost between 5 and 15
```sql
SELECT COUNT(*)
FROM film
WHERE rating = 'R'
AND replacement_cost BETWEEN 5 AND 15;
```

### Films with "Truman" in the title
```sql
SELECT COUNT(*)
FROM film
WHERE title LIKE '%Truman%';
```

---

# End of Notes
Feel free to continue adding sections as you progress through the course.

