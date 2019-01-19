# Basic Local Database

https://docs.microsoft.com/en-gb/visualstudio/data-tools/create-a-sql-database-by-using-a-designer


## Data modeling

In .NET, you have three choices for modeling and manipulating data in memory after you have retrieved it from a data source:

### Entity Framework 
The preferred Microsoft ORM technology. You can use it to program against relational data as first-class .NET objects. For new applications, it should be the default first choice when a model is required. It requires custom support from the underlying ADO.NET provider.

### LINQ to SQL 
An earlier-generation object-relational mapper. It works well for less complex scenarios but is no longer in active development.

### Datasets
https://docs.microsoft.com/en-gb/visualstudio/data-tools/accessing-data-in-visual-studio
The oldest of the three modeling technologies. It is designed primarily for rapid development of "forms over data" applications in which you are not processing huge amounts of data or performing complex queries or transformations. A DataSet object consists of DataTable and DataRow objects that logically resemble SQL database objects much more than .NET objects. For relatively simple applications based on SQL data sources, datasets might still be a good choice.

There is no requirement to use any of these technologies. In some scenarios, especially where performance is critical, you can simply use a DataReader object to read from the database and copy the values that you need into a collection object such as List<T>.

You can use SQLite to store and retrieve data in a light-weight database on the users device. This guide shows you how.
<br/>
SQL Basics TODO

## Code-First Migration

How to start:<br>
Add-Migration <migrationName>
Add-Migration <migrationName> -context <DbContextName>
Add-Migration <migrationName> -context <DbContextName> -force
Update-Database
Remove-Migration