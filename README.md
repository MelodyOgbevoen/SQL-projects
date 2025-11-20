# SQL-projects
# 💾 SQL Fundamentals Portfolio: Data Definition and Querying

## Project Overview

This repository contains SQL scripts and supporting documentation demonstrating proficiency in fundamental SQL concepts, including **Data Definition Language (DDL)** for database setup and **Data Manipulation Language (DML)** for complex querying. The projects utilize two well-known database schemas: **Northwind** (Sales/E-commerce) and the **World Database** (Geographic/Demographic data).

The repository includes SQL code files for creating and querying databases, along with several screenshots that document the specific tasks and show the successful execution of the queries.

***

## ⚙️ Core SQL Skills Demonstrated

The following essential SQL concepts and clauses were practiced in this portfolio:

### 1. Data Definition Language (DDL)
* **Database Creation:** Writing scripts to create and set up database schemas (`CREATE DATABASE`, `USE`).
* **Table Creation:** Defining table structures with necessary columns and data types (`CREATE TABLE`).
* **Data Population:** Inserting data into defined tables (`INSERT INTO`).

### 2. Data Manipulation Language (DML)
* **Data Retrieval:** Selecting specific data fields (`SELECT`, `WHERE`).
* **Joining Tables:** Combining data from multiple related tables using various `JOIN` types (e.g., **`INNER JOIN`** to link orders, customers, products, and employees).
* **Aggregation and Grouping:** Summarizing data using aggregate functions (`COUNT`, `SUM`) and organizing results with **`GROUP BY`**.
* **Sorting and Ordering:** Structuring output using **`ORDER BY`** (Ascending/Descending).
* **String Manipulation:** Using functions like `CONCAT_WS()` for clean output (e.g., combining first and last names).

***

## 📁 SQL Projects Deep Dive

### Project 1: Northwind Sales Analysis
* **File:** `Northwind Classwork Joins and Group By.sql`
* **Database Schema:** Northwind (E-commerce system containing tables like Customers, Orders, Employees, Products, etc.)
* **Focus:** Retrieving business intelligence insights through combining multiple tables and summarizing data.

#### Key Queries Practiced:
* Listing the number of orders sent by each shipper (`COUNT` and `GROUP BY`).
* Calculating the **Total Sales** for each product (`SUM(Quantity * Price)` with `JOIN`s).
* Listing the number of customers in each country.
* Identifying the total number of orders handled by each employee.

### Project 2: World Database Setup
* **File:** `create world db (1).sql`
* **Database Schema:** World (Geographic database containing City, Country, and CountryLanguage tables).
* **Focus:** Demonstrating foundational DDL skills by creating the database schema and populating the tables with large sets of initial data.

***

## 🖼️ Task Documentation and Solutions (Screenshots)

The following screenshots document specific tasks and show the successful execution and result sets of the SQL queries developed. The file names are descriptive of the task they solve.

| Screenshot (File Name) | Task or Query Demonstrated (Descriptive Name) | Core SQL Concept |
| :--- | :--- | :--- |
| `Screenshot 2025-11-20 104727.png` | **Orders Joined with Customer Details** | `INNER JOIN` (Orders & Customers) |
| `Screenshot 2025-11-20 104800.png` | **Employees Linked to Their Orders** | `INNER JOIN` (Employees & Orders) |
| `Screenshot 2025-11-20 104911.png` | **Product Details Joined with Suppliers/Categories** | `INNER JOIN` (Products & Suppliers/Categories) |
| `Screenshot 2025-11-20 105341.png` | **Count of Total Orders Sent by Each Shipper** | `COUNT()` and `GROUP BY` |
| `Screenshot 2025-11-20 105616.png` | **Calculation of Total Sales per Product** | `SUM(Quantity * Price)` and `GROUP BY` |
| `Screenshot 2025-11-20 105653.png` | **Count of Customers by Country** | `COUNT()` and `GROUP BY` |
| `Screenshot 2025-11-20 105725.png` | **Total Quantity Sold for Each Product Category** | Multiple `JOIN`s and `SUM()` / `GROUP BY` |

***

## 💻 How to Run the Code

1.  **Clone the Repository:** Download the repository files to your local machine.
2.  **Setup the World Database:** Open `create world db (1).sql` in your SQL client (e.g., MySQL Workbench) and execute the script to create and populate the database tables.
3.  **Run Queries:** Open `Northwind Classwork Joins and Group By.sql` and execute the specific queries to view the results documented in the screenshots.
