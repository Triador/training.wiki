### Show all databases:
`SHOW DATABASES;`
### Create database: 
`CREATE DATABASE database_name;`
### To use the database:
`USE database_name`
### Example of creating table:
```
### Show all tables:
`SHOW TABLES;`
CREATE TABLE table_name
(
    first_name VARCHAR(20) NOT NULL,
    last_name VARCHAR(20) NOT NULL,
    email VARCHAR (30),
    int weight DEC(4,2) NOT NULL DEFAULT 20,25,
    int height DEC(4,2) DEFAULT 30,44
);
```
### Table description:
`DESC table_name;`
### Delete table:
`DROP TABLE table_name;`
### Example of adding data to a table:
```
INSERT INTO table_name
(last_name, first_name, email, birthday)
VALUES
('Roman', 'Andreev', 'pro100anton@yandex.ru', '1994-09-05'); 
```
### Select all from table:
`SELECT * FROM table_name;`
### Example select with WHERE:
```
SELECT * FROM table_name
WHERE
first_name = 'roman';
```
### Example of selecting specific field:
```
SELECT email FROM table_name
WHERE
last_name = 'andreev';
```
### Example of selecting with AND and OR:
```
SELECT first_name FROM table_name
WHERE
weight = 20
AND
height > 30
OR
last_name = 'andreev';
```
### Selection of zero values:
```
SELECT first_name, weight, height FROM table_name
WHERE 
email IS NULL;
```
### Keyword LIKE:
```
SELECT first_name FROM table_name
WHERE
last_name LIKE '%ev';
```
**%** - This tells your software you're looking for all values in the last_name column that end with 'ev'.
If you use **_**(the underscore) is a stand-in for just one unknown character.
### Keyword BETWEEN:
```
SELECT drink_name FROM table_name
WHERE
calories BETWEEN 30 AND 60;
```
### If you need a lot of ORs, you can use IN keyword:
**Instead**
```
SELECT date_name FROM table_name
WHERE
rating = 'innovative'
OR
rating = 'fabulous'
OR
... ;
```
**Use**
```
SELECT date_name FROM table_name
WHERE
rating IN ('innovative', 'fabulous',
'delightful', 'pretty good');
```
**Or NOT IN:**
```
SELECT date_name FROM table_name
WHERE
rating NOT IN ('innovative', 'fabulous',
'delightful', 'pretty good');
```
### You can use NOT with BETWEEN and LIKE just as you can with IN:
```
SELECT drink_name FROM drink_info 
WHERE NOT carbs BETWEEN 3 AND 5;
```
```
SELECT date_name from black_book 
WHERE NOT date_name LIKE 'A%' 
AND NOT date_name LIKE 'B%';
```