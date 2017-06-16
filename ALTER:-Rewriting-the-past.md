### Renaming the table:
```
ALTER TABLE projekts
RENAME TO project_list;
```
### OUR SERVICES FOR EXISTING TABLES:
* **CHANGE** both the name and data type of an existing column *
* **MODIFY** the data type or position of an existing column * 
* **ADD** a column to your table—you pick the data type
* **DROP** a column from your table *

*- Possible loss of data may occur, no guarantees offered.
ADDITIONAL SERVICES
* **Rearrange** your columns (only available when using ADD)
### ALTER and CHANGE:
```
ALTER TABLE project_list
CHANGE COLUMN number
proj_id INT NOT NULL AUTO_INCREMENT,
ADD PRIMARY KEY (proj_id);
```