Library Management System
📌 Project Description

A SQL-based Library Management System designed to manage and organize library operations efficiently. The project maintains records of books, customers, employees, book issues, returns, and branch-related information using a relational database.

It demonstrates core SQL concepts including table creation, primary keys, foreign keys, data insertion, updates, joins, aggregate functions, subqueries, GROUP BY, and HAVING clauses.

🚀 Features
Manage employee records and salaries
Maintain customer registration details
Store book information, including category, author, publisher, rental price, and availability
Track issued books and issue dates
Track returned books and return dates
Establish relationships between tables using primary and foreign keys
Perform data analysis using SQL queries
Generate category-wise book counts
Identify available books
Retrieve employee and branch information
Analyze customer book-issuing activity
🛠️ Technologies Used
SQL
MySQL
Microsoft Excel – Dataset management
📂 Project Files
LibraryManagementSystem.sql – Contains database creation, table definitions, data insertion, updates, and SQL queries.
LibraryDataset_xlsx.xlsx – Contains the project dataset.
README.md – Project documentation.
🗃️ Database Tables

The project includes the following main tables:

Employee – Stores employee details such as ID, name, position, and salary.
Customer – Stores customer registration and address information.
Books – Maintains book details, availability, category, author, publisher, and rental price.
IssueStatus – Tracks books issued to customers.
ReturnStatus – Tracks returned books.
Branch – Stores branch-related information.
🔍 Sample SQL Operations

The project includes queries to:

Retrieve available books with their category and rental price.
List employees in descending order of salary.
Retrieve issued books along with customer information.
Count the total number of books in each category.
Find employees earning more than ₹50,000.
Identify customers who registered before a specific date and have not issued books.
Count employees in each branch.
Retrieve customers based on book issue dates.
Search for books belonging to a specific category.
Identify branches with more than a specified number of employees.
▶️ How to Run
Clone or download this repository.
Open MySQL Workbench or any MySQL-compatible SQL environment.
Create and select your database.
Import or open LibraryManagementSystem.sql.
Execute the SQL script.
Run the included queries to explore and analyze the library data.
📚 Concepts Demonstrated
DDL and DML
CREATE TABLE
ALTER TABLE
INSERT
UPDATE
SELECT
WHERE
ORDER BY
INNER JOIN
Subqueries
Aggregate Functions
GROUP BY
HAVING
Primary Keys
Foreign Keys and Referential Integrity
👩‍💻 Author

Harshitha Kogileru

