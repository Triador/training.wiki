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
1. Pulling the data out may allow you to write faster queries. For example, if most of the time you need to query the SSN and not much else, you could query just the smaller table.
2. If you have a column containing values you don’t yet know, you can isolate it and avoid NULL values in your main table.
3. You may wish to make some of your data less accessible. Isolating it can allow you to restrict access to it. For example, if you have a table of employees, you might want to keep their salary information out of the main table.
4. If you have a large piece of data, a BLOB type for example, you may want that large data in a separate table.

One-to-One: exactly one row of a parent table is related
to one row of a child table.
### Patterns of data: one-to-many:
One-to-many means that a record in Table A can have many matching records in Table B, but a record in Table B can only match one record in Table A.
### Patterns of data: getting to many-to-many:
Many woman own many pairs of shoes. If we created a table
containing women and another table containing shoes to keep
track of them all, we’d need to link many records to many
records since more than one woman can own a particular
make of shoe.