SQL - Structured Query Language
RDBMS - Relational Database Management System

The Most Important SQL Commands

    SELECT - extracts data from a database (+ SELECT DISTINCT)
    UPDATE - updates data in a database
    DELETE - deletes data from a database
    INSERT INTO - inserts new data into a database
    CREATE DATABASE - creates a new database
    ALTER DATABASE - modifies a database
    CREATE TABLE - creates a new table
    ALTER TABLE - modifies a table
    DROP TABLE - deletes a table
    CREATE INDEX - creates an index (search key)
    DROP INDEX - deletes an index

### WHERE
The WHERE clause is used to filter records. The WHERE clause can be combined with AND, OR, and NOT operators.
```sql
SELECT * FROM Customers WHERE Country='Germany' AND City='Berlin';
```
### ORDER BY
The ORDER BY keyword is used to sort the result-set in ascending (ASC) or descending order (DESC).
```sql
SELECT * FROM Customers ORDER BY Country DESC; 
```

### INSERT INTO
The INSERT INTO statement is used to insert new records in a table.
```sql
INSERT INTO Customers (CustomerName, ContactName, Address, City, PostalCode, Country)
VALUES ('Cardinal', 'Tom B. Erichsen', 'Skagen 21', 'Stavanger', '4006', 'Norway');
```