### UPDATE with a CASE expression
```
UPDATE movie_table 
SET category = CASE
WHEN drama = ‘T' THEN ‘drama'
WHEN comedy = ‘T' THEN ‘comedy'
WHEN action = ‘T' THEN ‘action'
WHEN gore = ‘T' THEN ‘horror'
WHEN scifi = ‘T' THEN ‘scifi'
WHEN for_kids = ‘T' THEN ‘family'
WHEN cartoon = ‘T' AND rating = 'G' THEN ‘family' 
ELSE 'misc'
END;
```
### ORDER a single column:
```
SELECT title, category
FROM movie_table 
WHERE
category = 'family' 
ORDER BY title;
```
### ORDER with two columns:
```
SELECT title, category, purchased FROM movie_table
ORDER BY category, purchased;
```
### Reverse the ORDER with DESC:
```
SELECT title, purchased
FROM movie_table
ORDER BY title ASC, purchased DESC;
```
We can put ASC there, but it’s not necessary. Just remember that ASC is the default order. If we want to order our data from Z to A or from 9 to 1, we have to use the DESC keyword.
GROUP BY:
```
SELECT first_name, SUM(sales) 
FROM cookie_sales
GROUP BY first_name
ORDER BY SUM(sales)DESC;
```
### AVG with GROUP BY:
```
SELECT first_name, AVG(sales) FROM cookie_sales
GROUP BY first_name;
```
### More functions:
MIN, MAX, COUNT

you can also get a list of the dates with no duplicates with keywords ### DISTINCT:
```
SELECT DISTINCT sale_date FROM cookie_sales
ORDER BY sale_date;
```
```
SELECT COUNT(DISTINCT sale_date)
FROM cookie_sales;
```
### LIMIT the number of results:
```
SELECT first_name, SUM(sales) 
FROM cookie_sales
GROUP BY first_name
ORDER BY SUM(sales)DESC 
LIMIT 2;
```
Or:
```
SELECT first_name, SUM(sales) 
FROM cookie_sales
GROUP BY first_name
ORDER BY SUM(sales) DESC 
LIMIT 1,1;
```
First parameter is the result to start with. Second parameter is how many results to return.
