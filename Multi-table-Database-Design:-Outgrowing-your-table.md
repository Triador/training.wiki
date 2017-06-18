### CREATE a table with a FOREIGN KEY:
```
CREATE TABLE interests (
int_id INT NOT NULL AUTO_INCREMENT PRIMARY KEY, 
interest VARCHAR(50) NOT NULL,
contact_id INT NOT NULL,
CONSTRAINT my_contacts_contact_id_fk 
FOREIGN KEY (contact_id)
REFERENCES my_contacts (contact_id)
);
```
### Patterns of data: when to use one-to-one tables:
Actually, no. We won’t use one-to-one tables all that often.
There are only a few reasons why you might connect your tables in a one-to-one relationship.
When to use one-to-one tables
It generally makes more sense to leave one-to-one data in your main table, but there are a few advantages you can get from pulling those columns out at times:
_1. Pulling the data out may allow you to write faster queries. For example, if most of the time you need to query the SSN and not much else, you could query just the smaller table._
_2. If you have a column containing values you don’t yet know, you can isolate it and avoid NULL values in your main table._
_3. You may wish to make some of your data less accessible. Isolating it can allow you to restrict access to it. For example, if you have a table of employees, you might want to keep their salary information out of the main table._
_4. If you have a large piece of data, a BLOB type for example, you may want that large data in a separate table._

One-to-One: exactly one row of a parent table is related
to one row of a child table.