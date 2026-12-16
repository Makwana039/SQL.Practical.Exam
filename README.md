# 📚 Smart Library Management System (MySQL)

## 📌 Project Overview

The **Smart Library Management System** is a SQL-based database project developed using MySQL. It is designed to manage library operations efficiently, including book records, author information, member details, and borrowing transactions.

This project demonstrates practical implementation of SQL concepts, ranging from basic CRUD operations to advanced SQL techniques such as subqueries, window functions, and CASE expressions.

## 🎯 Project Objectives

- Create and manage a structured library database.
- Maintain book and author information.
- Store library member details.
- Track book borrowing and returning transactions.
- Calculate borrowing fines.
- Retrieve meaningful information using SQL queries.
- Apply basic and advanced SQL concepts to real-world scenarios.

## 🛠️ Technologies Used

- **Database:** MySQL
- **Language:** SQL
- **Environment:** MySQL 8.4
- **Version Control:** Git & GitHub

## 🗄️ Database Structure

**Database Name:** `SmartLibraryDB`

The project contains four main tables:

| Table Name | Description |
|---|---|
| Authors | Stores author details. |
| Books | Stores book information and availability. |
| Members | Stores library member information. |
| Transactions | Records book borrowing and returning activities. |

### 🔗 Database Relationships

- One author can have multiple books.
- One member can have multiple borrowing transactions.
- One book can appear in multiple transactions.
- Foreign keys maintain relationships between tables.

## 📖 SQL Concepts Implemented

### 1. CRUD Operations
- INSERT
- SELECT
- UPDATE
- DELETE

### 2. SQL Clauses
- WHERE
- HAVING
- LIMIT

### 3. SQL Operators
- AND
- OR
- NOT

### 4. Sorting and Grouping
- ORDER BY
- GROUP BY

### 5. Aggregate Functions
- SUM()
- AVG()
- MAX()
- MIN()
- COUNT()

### 6. Database Constraints
- PRIMARY KEY
- FOREIGN KEY
- UNIQUE
- NOT NULL
- DEFAULT
- AUTO_INCREMENT

### 7. Joins
- INNER JOIN
- LEFT JOIN
- RIGHT JOIN
- Simulated FULL OUTER JOIN using UNION

### 8. Subqueries
- IN
- NOT IN
- Nested SELECT queries

### 9. Date and Time Functions
- YEAR()
- DATEDIFF()
- DATE_SUB()
- CURDATE()
- DATE_FORMAT()
- IFNULL()

### 10. String Manipulation Functions
- UPPER()
- TRIM()
- COALESCE()

### 11. Window Functions
- RANK()
- COUNT() OVER()
- AVG() OVER()
- PARTITION BY
- ORDER BY
- ROWS BETWEEN

### 12. CASE Expressions
- Membership status classification
- Book category classification

## ⚙️ How to Run the Project

1. Clone this repository:

   ```bash
   git clone <YOUR_REPOSITORY_URL>
   ```

2. Open MySQL Workbench or your preferred MySQL environment.

3. Open the SQL project file.

4. Execute the SQL script.

5. The database `SmartLibraryDB` will be created automatically.

6. Run the queries to explore the database operations and results.

## 💡 Sample Queries and Use Cases

Some practical operations performed in this project include:

- Retrieve all books currently available.
- Find the five most expensive books.
- Identify the most borrowed book.
- Calculate the average price of library books.
- Find members who have never borrowed a book.
- Calculate borrowing duration and estimated fines.
- Rank books according to borrowing frequency.
- Classify members as Active or Inactive.
- Categorize books based on publication year.

## 📊 Learning Outcomes

Through this project, I practiced:

- Designing relational databases.
- Creating tables and defining relationships.
- Implementing primary and foreign key constraints.
- Writing SQL queries for data manipulation.
- Performing data analysis using aggregate functions.
- Retrieving related information using different joins.
- Solving problems using subqueries.
- Working with dates, strings, and conditional expressions.
- Applying advanced SQL window functions.

## 🚀 Future Improvements

- Implement automated book issue and return management.
- Add a book reservation system.
- Introduce automated fine calculation and payment tracking.
- Add member login and authentication.
- Develop a user-friendly interface.
- Generate library activity and borrowing reports.

## 👨‍💻 Author

## 🎓 Data Science Student

---

⭐ If you find this project useful, consider giving the repository a star!
**Project:** Smart Library Management System  
**Category:** SQL / Database Management  
**Status:** Completed
