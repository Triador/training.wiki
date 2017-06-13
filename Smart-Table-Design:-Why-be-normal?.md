### there are some very broad steps you can follow when you’re creating a table:
1. **Pick your thing, the one thing you want your table to describe.**
_What’s the main thing you want your table to be about? Does your table describe clowns, cows, doughnuts, people?_

2. **Make a list of the information you need to know about your one thing when you’re using the table.**
_How will you use this table?_

3. **Using the list, break down the information about your thing into pieces you can use for organizing your table.**
_How can you most easily query this table? Do your columns contain atomic data to make your queries short and to the point?_
### Here are the official rules of atomic data:
* RULE 1: **A column with atomic data can't have several values of the same type of data in that column.**
* RULE 2: **A table with atomic data can't have multiple columns with the same type of data.**
### To get code CREATE:
```
SHOW CREATE TABLE my_contacts;
```
### Create table with PRIMARY KEY:
```
CREATE TABLE my_contacts (
contact_id INT NOT NULL AUTO_INCREMENT,
last_name varchar(30) default NULL, 
first_name varchar(20) default NULL, 
email varchar(50) default NULL,
status varchar(20) default NULL,
interests varchar(100) default NULL,
PRIMARY KEY (contact_id)
)
```
### SHOW for anything else:
```
SHOW COLUMNS FROM tablename;
```
This command will display all the columns in your table and their data type along with any other column-specific details.
```
SHOW CREATE DATABASE databasename;
```
Just like the SHOW CREATE table, you’ll get the command that would exactly recreate your database.
```
SHOW INDEX FROM tablename;
```
This command will display any columns that are indexed and what type of index they have. So far, the only index we’ve looked at are primary keys.
```
SHOW WARNINGS;
```
If you get a message on your console that your SQL command has caused warnings, type this to see the actual warnings.
### Adding a PRIMARY KEY to an existing table
```
ALTER TABLE my_contacts
ADD COLUMN contact_id INT NOT NULL AUTO_INCREMENT FIRST, 
ADD PRIMARY KEY (contact_id);
```
### FIRST NORMAL FORM (1NF)
Each row of data must contain atomic values, and each row of data must have a unique identifier.