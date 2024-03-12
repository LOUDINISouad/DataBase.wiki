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
* **A subquery** is a query that is nested inside a SELECT , INSERT , UPDATE , or DELETE statement, or inside another subquery. 
* Subqueries (also known as inner queries or nested queries) are a tool for performing operations in multiple steps. For example, if you wanted to take the sums of several columns, then average all of those values, you'd need to do each aggregation in a distinct step.











