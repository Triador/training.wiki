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
### MODIFY:
```
ALTER TABLE project_list
MODIFY COLUMN proj_desc VARCHAR(120);
```
### DROP:
```
ALTER TABLE project list
DROP COLUMN start date;
```
### DROP PRIMARY KEY:
```
ALTER TABLE your_table DROP PRIMARY KEY;
````
### To SELECT the last two characters
Use RIGHT() and LEFT() to select a specified number of characters from a column.
```
SELECT RIGHT(location, 2) FROM my_contacts;
```
### To SELECT everything in front of the comma
Use SUBSTRING_INDEX()to grab part of the column, or substring. This one will find everything in front of a specific character or string. So we can put our comma in quotes, and SUBSTRING_INDEX() will select everything in front of it.
```
SELECT SUBSTRING_INDEX(location, ',', 1) FROM my_contacts;
```
It’s “1” because it’s looking for the first comma. If it were “2” it would keep going until it found a second comma and grab everything in front of that.
### Here’s a list of some of the more common and helpful string functions:
* **SUBSTRING(your_string, start_position, length)** gives you part of your_string, starting at the letter in the start_position. length is how much of the string you get back.
* **UPPER(your_string) and LOWER(your_string)** will change everything in the string to uppercase or lowercase, respectively.
* **REVERSE(your_string)** does just that; it reverses the order of letters in your string. SELECT REVERSE('spaGHEtti');
* **LTRIM(your_string) and RTRIM(your_string)** returns your string with extra spaces removed from before (to the left of) or after (to the right of) a string.
* **LENGTH(your_string)** returns a count of how many characters are in your string.