### SUBSTR:
```
UPDATE my_contacts
SET interests = SUBSTR(interests, LENGTH(interest1)+2);
```