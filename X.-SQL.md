SQL - Structured Query Language<br />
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

#### WHERE
The WHERE clause is used to filter records. The WHERE clause can be combined with AND, OR, and NOT operators.
```sql
SELECT CustomerName, City FROM Customers;
SELECT * FROM Customers WHERE Country='Germany' AND City='Berlin';
```
#### ORDER BY
The ORDER BY keyword is used to sort the result-set in ascending (ASC) or descending order (DESC).
```sql
SELECT * FROM Customers ORDER BY Country DESC; 
```

#### INSERT INTO
The INSERT INTO statement is used to insert new records in a table.
```sql
INSERT INTO Customers (CustomerName, ContactName, Address, City, PostalCode, Country)
VALUES ('Cardinal', 'Tom B. Erichsen', 'Skagen 21', 'Stavanger', '4006', 'Norway');
```

#### UPDATE
The UPDATE statement is used to modify the existing records in a table.
```sql
UPDATE Customers SET ContactName = 'Alfred Schmidt', City= 'Frankfurt' WHERE CustomerID = 1;
```

#### DELETE
The DELETE statement is used to delete existing records in a table.
```sql
DELETE FROM Customers WHERE CustomerName='Alfreds Futterkiste';
```

#### MIN MAX, COUNT, AVG, SUM
The MIN() function returns the smallest value of the selected column.
The MAX() function returns the largest value of the selected column.
The COUNT() function returns the number of rows that matches a specified criteria.
The AVG() function returns the average value of a numeric column.
The SUM() function returns the total sum of a numeric column.
```sql
SELECT MIN(Price) AS SmallestPrice FROM Products;
SELECT SUM(Quantity) FROM OrderDetails; 
```

#### LIKE
The LIKE operator is used in a WHERE clause to search for a specified pattern in a column.
There are two wildcards used in conjunction with the LIKE operator:
    % - The percent sign represents zero, one, or multiple characters
    _ - The underscore represents a single character
```sql
SELECT * FROM Customers
WHERE CustomerName LIKE 'a%'; 
```

#### IN
The IN operator allows you to specify multiple values in a WHERE clause.
The IN operator is a shorthand for multiple OR conditions.
```sql
WHERE Country NOT IN ('Germany', 'France', 'UK');
```

#### ALIAS
SQL aliases are used to give a table, or a column in a table, a temporary name.
```sql
SELECT CustomerID AS ID, CustomerName AS Customer FROM Customers; 
```

## JOINS

    (INNER) JOIN: Returns records that have matching values in both tables
    LEFT (OUTER) JOIN: Return all records from the left table, and the matched records from the right table
    RIGHT (OUTER) JOIN: Return all records from the right table, and the matched records from the left table
    FULL (OUTER) JOIN: Return all records when there is a match in either left or right table

#### INNER JOIN
The INNER JOIN keyword selects records that have matching values in both tables.
```sql
SELECT Orders.OrderID, Customers.CustomerName
FROM Orders
INNER JOIN Customers ON Orders.CustomerID = Customers.CustomerID;
```

#### LEFT JOIN
The LEFT JOIN keyword returns all records from the left table (table1), and the matched records from the right table (table2). The result is NULL from the right side, if there is no match.

The following SQL statement will select all customers, and any orders they might have:
```sql
SELECT Customers.CustomerName, Orders.OrderID
FROM Customers
LEFT JOIN Orders ON Customers.CustomerID = Orders.CustomerID
ORDER BY Customers.CustomerName;
```
#### RIGHT JOIN
The RIGHT JOIN keyword returns all records from the right table (table2), and the matched records from the left table (table1). The result is NULL from the left side, when there is no match

The following SQL statement will return all employees, and any orders they might have placed:
```sql
SELECT Orders.OrderID, Employees.LastName, Employees.FirstName
FROM Orders
RIGHT JOIN Employees ON Orders.EmployeeID = Employees.EmployeeID
ORDER BY Orders.OrderID;
```

#### FULL OUTER JOIN
The FULL OUTER JOIN keyword return all records when there is a match in either left (table1) or right (table2) table records.
```sql
SELECT Customers.CustomerName, Orders.OrderID
FROM Customers
FULL OUTER JOIN Orders ON Customers.CustomerID=Orders.CustomerID
ORDER BY Customers.CustomerName;
```
#### SELF JOIN
A self JOIN is a regular join, but the table is joined with itself.

#### UNION
The UNION operator is used to combine the result-set of two or more SELECT statements. Union is distinct. Use UNION ALL to return all (duplicated) values.

    Each SELECT statement within UNION must have the same number of columns
    The columns must also have similar data types
    The columns in each SELECT statement must also be in the same order

```sql
SELECT City FROM Customers UNION SELECT City FROM Suppliers ORDER BY City;
```

#### GROUP BY
The GROUP BY statement is often used with aggregate functions (COUNT, MAX, MIN, SUM, AVG) to group the result-set by one or more columns.
```sql
SELECT COUNT(CustomerID), Country FROM Customers GROUP BY Country;
```

#### HAVING
The HAVING clause was added to SQL because the WHERE keyword could not be used with aggregate functions.
```sql
SELECT COUNT(CustomerID), Country FROM Customers GROUP BY Country HAVING COUNT(CustomerID) > 5;
```

#### EXISTS
The EXISTS operator is used to test for the existence of any record in a subquery.
The EXISTS operator returns true if the subquery returns one or more records.
The following SQL statement returns TRUE and lists the suppliers with a product price less than 20:
```sql
SELECT SupplierName FROM Suppliers WHERE EXISTS (SELECT ProductName FROM Products WHERE SupplierId = Suppliers.supplierId AND Price < 20); 
```

#### ANY ALL
The ANY and ALL operators are used with a WHERE or HAVING clause.
The ANY operator returns true if any of the subquery values meet the condition.
The ALL operator returns true if all of the subquery values meet the condition.

#### SELECT INTO
The SELECT INTO statement copies data from one table into a new table.
```sql
SELECT * INTO CustomersBackup2017 FROM Customers; 
```

#### STORED PROCEDURE
A stored procedure is a prepared SQL code that you can save, so the code can be reused over and over again.
```sql
CREATE PROCEDURE SelectAllCustomers
AS
SELECT * FROM Customers
GO;

EXEC SelectAllCustomers;

CREATE PROCEDURE SelectAllCustomers @City nvarchar(30), @PostalCode nvarchar(10)
AS
SELECT * FROM Customers WHERE City = @City AND PostalCode = @PostalCode
GO;

EXEC SelectAllCustomers City = "London", PostalCode = "WA1 1DP"; 
```

#### TRIGGERS
A trigger is a special type of stored procedure that automatically executes when an event occurs in the database server.
```sql
CREATE TRIGGER reminder1  
ON Sales.Customer  
AFTER INSERT, UPDATE   
AS RAISERROR ('Notify Customer Relations', 16, 10);  
GO  
```

# DATABASES

#### Basic Operations
```sql
CREATE DATABASE testDB; 
DROP DATABASE testDB;

CREATE TABLE Persons (
    PersonID int,
    LastName varchar(255),
    FirstName varchar(255),
    Address varchar(255),
    City varchar(255)
);

DROP TABLE Shippers;
```

#### ALTER TABLE
The ALTER TABLE statement is used to add, delete, or modify columns in an existing table.
The ALTER TABLE statement is also used to add and drop various constraints on an existing table.
```sql
ALTER TABLE Customers ADD Email varchar(255);
ALTER TABLE Customers DROP COLUMN Email;
ALTER TABLE table_name
ALTER COLUMN column_name datatype; 
```

### CONSTRAINS

    NOT NULL - Ensures that a column cannot have a NULL value
    UNIQUE - Ensures that all values in a column are different
    PRIMARY KEY - A combination of a NOT NULL and UNIQUE. Uniquely identifies each row in a table
    FOREIGN KEY - Uniquely identifies a row/record in another table
    CHECK - Ensures that all values in a column satisfies a specific condition
    DEFAULT - Sets a default value for a column when no value is specified
    INDEX - Used to create and retrieve data from the database very quickly

```sql
ALTER TABLE Persons ADD PRIMARY KEY (ID); 
```

### INDEX
The CREATE INDEX statement is used to create indexes in tables.

Indexes are used to retrieve data from the database very fast. The users cannot see the indexes, they are just used to speed up searches/queries.
```sql
CREATE INDEX idx_lastname ON Persons (LastName); 
DROP INDEX index_name ON table_name;
```


#### VIEW
In SQL, a view is a virtual table based on the result-set of an SQL statement.
A view contains rows and columns, just like a real table. The fields in a view are fields from one or more real tables in the database. You can add SQL functions, WHERE, and JOIN statements to a view and present the data as if the data were coming from one single table.

```sql
CREATE VIEW [Brazil Customers] AS
SELECT CustomerName, ContactName
FROM Customers
WHERE Country = "Brazil"; 

SELECT * FROM [Brazil Customers]; 

--update
CREATE OR REPLACE VIEW [Brazil Customers] AS
SELECT CustomerName, ContactName, City
FROM Customers
WHERE Country = "Brazil"; 

--drop
DROP VIEW [Brazil Customers]; 
```