# SQL Practice Repository 🗄️

Welcome to my SQL Practice Repository! This repository documents my journey of learning and practising SQL using **MySQL**.

I am building my SQL fundamentals through hands-on exercises, query writing, problem-solving, and database management.

## 🎯 Learning Objectives

- Understand relational databases.
- Create and manage databases and tables.
- Practise SQL commands and constraints.
- Retrieve and filter data efficiently.
- Perform data manipulation using SQL.
- Solve SQL problems for technical interviews and placements.
- Prepare for LeetCode SQL challenges.
- Done for 2 LeetCode Question.   

## 🛠️ Technologies Used

- **Database:** MySQL
- **Language:** SQL
- **Platform:** MySQL Workbench 

## 📚 Topics Covered

### 1. Database Fundamentals
- CREATE DATABASE
- USE DATABASE
- DROP DATABASE
- CREATE TABLE
- DROP TABLE

### 2. Constraints
- PRIMARY KEY
- FOREIGN KEY
- UNIQUE
- NOT NULL
- DEFAULT
- CHECK
- ON DELETE CASCADE
- ON UPDATE CASCADE
- ON DELETE SET NULL
- delete

### 3. Data Manipulation
- INSERT
- UPDATE
- DELETE

### 4. Data Retrieval
- SELECT
- DISTINCT
- WHERE
- AND / OR / NOT
- IN
- BETWEEN
- LIKE
- IS NULL

### 5. Data Sorting and Grouping
- ORDER BY
- LIMIT
- GROUP BY
- HAVING

### 6. Aggregate Functions
- COUNT()
- SUM()
- AVG()
- MIN()
- MAX()

## 🗂️ Database Project

For practice, I created a database named `SQL_PRACTICE` with three tables:

| Table | Description |
|---|---|
| Department | Stores department details |
| Employee | Stores employee information |
| Project | Stores project details |

### Database Relationships

- Employee references Department through `dept_id`.
- Employee has a self-referencing relationship through `manager_id`.
- Project references Department through `dept_id`.

## 💻 Practice Highlights

Some of the queries I have practised:

- Finding employees based on salary and age.
- Filtering employees by city and department.
- Updating employee salaries by percentage.
- Deleting records using multiple conditions.
- Grouping employees by city.
- Finding average and maximum salaries.

## 📈 Learning Progress

I am continuously improving my SQL skills through:

- Hands-on SQL exercises.
- Mixed-topic practice questions.
- LeetCode SQL problems.
- Database creation and manipulation.

## 🚀 Upcoming Topics

- SQL JOINs
- Subqueries
- UNION and UNION ALL
- CASE Statements
- Common Table
