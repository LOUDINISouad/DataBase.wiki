Welcome to the DataBase wiki!
before we start our missions we need to [Connect our sqlite database with python ](https://reintech.io/blog/connect-to-database-with-python)
# 🚀 Basic SQL Practice 📚
## Mission 1: "SQL Basics & Data Querying" 🎓
1. SQL Basics:
SQL (Structured Query Language) is a special language used to communicate with relational databases. It allows you to perform various tasks such as:
* Retrieving data: This involves selecting specific information from the database tables.
* Manipulating data: You can use SQL to insert, update, or delete data within the database.
* Controlling access: SQL can be used to define who can access the database and what actions they can perform. 
2. Data Querying:
Data querying is the process of retrieving specific information from a database using SQL statements. These statements specify which data you want to see and how you want it filtered or ordered.
3. Customers Table:
Imagine the customers table as a giant spreadsheet containing information about your customers. Each row represents a single customer, and each column holds a specific detail, like their name, address, city, etc.
4. In SQL, **filtering** refers to the process of selecting specific rows from a table based on certain conditions. This allows you to narrow down the results to only the data you're interested in.

## Mission 2: "Data Manipulation & Management" 📜
1. Data Manipulation:
This involves **altering, organizing, and restructuring existing data **to make it more usable and valuable. It includes activities like:
* Inserting: Adding new data to a database, such as creating a new customer record.
* Updating: Modifying existing data, such as changing a customer's address.
* Deleting: Removing unwanted or outdated data, such as deleting an inactive customer record.
* Sorting: Arranging data based on specific criteria, like ordering customers alphabetically.
* Filtering: Selecting specific data that meets certain conditions, like finding customers in a particular city.
2. Data Management:
This focuses on the overall** planning, organization, and control of data throughout its lifecycle.** It includes:
* Defining data standards: Establishing guidelines for data format, consistency, and quality.
* Implementing security measures: Protecting data from unauthorized access, modification, or loss.
* Creating backups: Ensuring data can be recovered in case of system failure.
* Monitoring data usage: Tracking how data is accessed and used within the system.
Effectively combining data manipulation and management allows you to maintain accurate, organized, and accessible data that can be used to make informed decisions and improve various aspects of your operations.

## Mission 3: "Simple Joins & Relationships" 🌌

Joins in Relational Databases:
In the context of relational databases, a** join** is a mechanism used to combine rows from two or more tables based on a related column between them. The INNER JOIN is one of the most common types of joins, and it returns only the rows where there is a match between the columns specified in the join condition.

Components:
* Tables: Organize data in rows (records) and columns (attributes).
* Relationships: Defined through common columns (foreign keys) linking data between tables.
* JOIN condition: Specifies which columns from each table to compare for matching values.
In essence, INNER JOIN lets you extract specific data by combining related information from multiple tables in a single operation.
`SELECT column_name(s)`
`FROM table1`
`INNER JOIN table2`
`ON table1.column_name = table2.column_name;`
* **(INNER) JOIN**: Returns records that have matching values in both tables.
* **LEFT (OUTER) JOIN** : Returns all records from the left table, and the matched records from the right table.

## Mission 4: "Grouping Data & Aggregations" 🔄
Aggregate functions operate on groups of data created by the `GROUP BY` clause and return a single summarized value for each group:

* **COUNT(*)**: Counts the total number of rows in each group.
* **AVG(column_name)**: Calculates the average value of the specified column within each group.
* **MAX(column_name)**: Returns the maximum value of the specified column within each group.
* **MIN(column_name)**: Returns the minimum value of the specified column within each group.

## Mission 5: "Subqueries & Nested Queries" 📦
**A subquery** is a SQL query nested within another query, allowing you to retrieve data from one or more tables based on the result of an inner query. **Subqueries** can be used in various SQL statements, including _SELECT, INSERT, UPDATE, and DELETE_, but they are most commonly found in the WHERE clause of a SELECT statement.

Syntax of a Basic Subquery:
`SELECT column1, column2`

`FROM table1`

`WHERE column3 operator (SELECT column4 FROM table2 WHERE condition);`

In this syntax:
* table1 is the outer query's table.
* column1, column2, and column3 are columns from table1.
* condition is a condition that filters rows from table2.
* column4 is a column from table2.
* operator is a comparison operator such as =, >, <, etc.
There are a few rules that subqueries must follow:
1. Subqueries must be **enclosed within parentheses**
2. A subquery can have only one column specified in the SELECT clause. But if you want a subquery to compare multiple columns, those columns must be selected in the main query.
3. Subqueries that return more than one row can only be used with multiple value operators, such as the IN operator which allows you to specify multiple values in a WHERE clause.
4. A subquery can’t be nested in a SET command. The SET command is used with UPDATE to specify which columns (and values) are to be updated in a table.
To see all cases, Read this blog post [Here](https://medium.com/@marquesjef/leveraging-subqueries-in-sql-enhancing-data-aggregation-with-case-and-having-bbfc9aaeda2)

## Mission 6: "Database Functions & Expressions" ⚡


## Mission 7: "Data Integrity & Constraints" 🌊
Data integrity ensures data is valid, accurate and consistent across the database. This is important for reliability and avoiding errors.
Constraints are rules enforced by the database to maintain integrity. The main ones are:

* PRIMARY KEY - Uniquely identifies each row in a table
* FOREIGN KEY - Links a column to a PRIMARY KEY in another table to enforce relationships
* NOT NULL - Requires a column to not be empty
* UNIQUE - Requires all values in a column to be unique


