#  Library Management System - Database Project

![MySQL](https://img.shields.io/badge/MySQL-005C84?style=for-the-badge&logo=mysql&logoColor=white)
![XAMPP](https://img.shields.io/badge/XAMPP-FB7A24?style=for-the-badge&logo=xampp&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)

A comprehensive Database Management System (DBMS) project for managing library operations including book inventory, member management, book issuing/returning, and staff administration.

##  Table of Contents
- [Overview](#overview)
- [Features](#features)
- [Database Schema](#database-schema)
- [Installation](#installation)
- [Database Setup](#database-setup)
- [SQL Queries](#sql-queries)
- [Query Categories](#query-categories)
- [Sample Outputs](#sample-outputs)
- [Technologies Used](#technologies-used)
- [Contributing](#contributing)
- [License](#license)

##  Overview

This Library Management System is designed to efficiently manage all aspects of library operations:
- **Book Management**: Track book inventory, categories, and availability
- **Member Management**: Register and manage library members with different membership types
- **Issue & Return System**: Monitor book borrowing and returns with due dates
- **Staff Management**: Maintain staff records and salaries
- **Fine Calculation**: Automatic fine tracking for late returns

##  Features

-  4 normalized database tables with proper relationships
-  30+ comprehensive SQL queries covering all operations
-  Foreign key constraints for data integrity
-  Support for multiple membership types (Premium, Standard, Student)
-  Fine tracking system for overdue books
-  Comprehensive reporting capabilities
-  Easy to extend and customize

##  Database Schema

### Tables Overview

#### 1️ **Books Table**
Stores information about all books in the library.

| Column Name | Data Type | Constraints | Description |
|------------|-----------|-------------|-------------|
| Book_ID | INT | PRIMARY KEY, AUTO_INCREMENT | Unique book identifier |
| Title | VARCHAR(200) | NOT NULL | Book title |
| Author | VARCHAR(100) | NOT NULL | Author name |
| Publisher | VARCHAR(100) | | Publisher name |
| ISBN | VARCHAR(20) | UNIQUE | ISBN number |
| Category | VARCHAR(50) | | Book category |
| Quantity | INT | DEFAULT 0 | Available copies |
| Price | DECIMAL(10,2) | | Book price |

#### 2️ **Members Table**
Contains member registration and profile information.

| Column Name | Data Type | Constraints | Description |
|------------|-----------|-------------|-------------|
| Member_ID | INT | PRIMARY KEY, AUTO_INCREMENT | Unique member identifier |
| Name | VARCHAR(100) | NOT NULL | Member name |
| Email | VARCHAR(100) | UNIQUE | Email address |
| Phone | VARCHAR(15) | | Phone number |
| Address | VARCHAR(200) | | Residential address |
| Join_Date | DATE | | Membership start date |
| Membership_Type | VARCHAR(20) | | Premium/Standard/Student |

#### 3️ **Issue_Details Table**
Tracks all book borrowing and return transactions.

| Column Name | Data Type | Constraints | Description |
|------------|-----------|-------------|-------------|
| Issue_ID | INT | PRIMARY KEY, AUTO_INCREMENT | Unique issue identifier |
| Book_ID | INT | FOREIGN KEY | Reference to Books table |
| Member_ID | INT | FOREIGN KEY | Reference to Members table |
| Issue_Date | DATE | | Book issue date |
| Due_Date | DATE | | Return due date |
| Return_Date | DATE | | Actual return date |
| Fine_Amount | DECIMAL(10,2) | DEFAULT 0 | Fine for late return |

#### 4 **Staff Table**
Manages library staff information.

| Column Name | Data Type | Constraints | Description |
|------------|-----------|-------------|-------------|
| Staff_ID | INT | PRIMARY KEY, AUTO_INCREMENT | Unique staff identifier |
| Name | VARCHAR(100) | NOT NULL | Staff name |
| Position | VARCHAR(50) | | Job position |
| Email | VARCHAR(100) | UNIQUE | Email address |
| Phone | VARCHAR(15) | | Phone number |
| Salary | DECIMAL(10,2) | | Monthly salary |
| Join_Date | DATE | | Employment start date |

###  Entity Relationship Diagram

```
┌─────────────┐         ┌──────────────────┐         ┌─────────────┐
│   BOOKS     │         │  ISSUE_DETAILS   │         │   MEMBERS   │
├─────────────┤         ├──────────────────┤         ├─────────────┤
│ Book_ID (PK)│◄────────│ Book_ID (FK)     │────────►│Member_ID(PK)│
│ Title       │         │ Member_ID (FK)   │         │ Name        │
│ Author      │         │ Issue_Date       │         │ Email       │
│ Publisher   │         │ Due_Date         │         │ Phone       │
│ ISBN        │         │ Return_Date      │         │ Address     │
│ Category    │         │ Fine_Amount      │         │ Join_Date   │
│ Quantity    │         └──────────────────┘         │ Member_Type │
│ Price       │                                      └─────────────┘
└─────────────┘         
                        ┌─────────────┐
                        │    STAFF    │
                        ├─────────────┤
                        │Staff_ID (PK)│
                        │ Name        │
                        │ Position    │
                        │ Email       │
                        │ Phone       │
                        │ Salary      │
                        │ Join_Date   │
                        └─────────────┘
```

##  Installation

### Prerequisites
- XAMPP (Apache + MySQL) or any MySQL server
- MySQL Workbench (optional, for GUI)
- Command line access to MySQL

### Steps

1. **Install XAMPP**
   ```bash
   # Download from: https://www.apachefriends.org/
   # Start Apache and MySQL services from XAMPP Control Panel
   ```

2. **Access MySQL**
   ```bash
   # Via Command Line
   mysql -u root -p
   
   # Or use phpMyAdmin
   # Navigate to: http://localhost/phpmyadmin
   ```

3. **Clone this repository** (optional)
   ```bash
   git clone https://github.com/yourusername/library-management-system.git
   cd library-management-system
   ```

## 💾 Database Setup

### Step 1: Create Database

```sql
CREATE DATABASE Library_Management_System;
USE Library_Management_System;
```

### Step 2: Create Tables

#### Create Books Table
```sql
CREATE TABLE Books (
    Book_ID INT PRIMARY KEY AUTO_INCREMENT,
    Title VARCHAR(200) NOT NULL,
    Author VARCHAR(100) NOT NULL,
    Publisher VARCHAR(100),
    ISBN VARCHAR(20) UNIQUE,
    Category VARCHAR(50),
    Quantity INT DEFAULT 0,
    Price DECIMAL(10,2)
);
```

#### Create Members Table
```sql
CREATE TABLE Members (
    Member_ID INT PRIMARY KEY AUTO_INCREMENT,
    Name VARCHAR(100) NOT NULL,
    Email VARCHAR(100) UNIQUE,
    Phone VARCHAR(15),
    Address VARCHAR(200),
    Join_Date DATE,
    Membership_Type VARCHAR(20)
);
```

#### Create Issue_Details Table
```sql
CREATE TABLE Issue_Details (
    Issue_ID INT PRIMARY KEY AUTO_INCREMENT,
    Book_ID INT,
    Member_ID INT,
    Issue_Date DATE,
    Due_Date DATE,
    Return_Date DATE,
    Fine_Amount DECIMAL(10,2) DEFAULT 0,
    FOREIGN KEY (Book_ID) REFERENCES Books(Book_ID),
    FOREIGN KEY (Member_ID) REFERENCES Members(Member_ID)
);
```

#### Create Staff Table
```sql
CREATE TABLE Staff (
    Staff_ID INT PRIMARY KEY AUTO_INCREMENT,
    Name VARCHAR(100) NOT NULL,
    Position VARCHAR(50),
    Email VARCHAR(100) UNIQUE,
    Phone VARCHAR(15),
    Salary DECIMAL(10,2),
    Join_Date DATE
);
```

### Step 3: Insert Sample Data

#### Insert Books
```sql
INSERT INTO Books (Title, Author, Publisher, ISBN, Category, Quantity, Price) VALUES
('The Great Gatsby', 'F. Scott Fitzgerald', 'Scribner', '978-0743273565', 'Fiction', 5, 299.00),
('To Kill a Mockingbird', 'Harper Lee', 'HarperCollins', '978-0061120084', 'Fiction', 3, 350.00),
('1984', 'George Orwell', 'Penguin Books', '978-0452284234', 'Science Fiction', 4, 275.00),
('Pride and Prejudice', 'Jane Austen', 'Penguin Classics', '978-0141439518', 'Romance', 6, 225.00),
('The Catcher in the Rye', 'J.D. Salinger', 'Little Brown', '978-0316769488', 'Fiction', 2, 320.00),
('Harry Potter and the Sorcerer Stone', 'J.K. Rowling', 'Scholastic', '978-0439708180', 'Fantasy', 8, 450.00),
('The Hobbit', 'J.R.R. Tolkien', 'Houghton Mifflin', '978-0547928227', 'Fantasy', 4, 380.00),
('Introduction to Algorithms', 'Thomas Cormen', 'MIT Press', '978-0262033844', 'Computer Science', 3, 850.00),
('Clean Code', 'Robert Martin', 'Prentice Hall', '978-0132350884', 'Programming', 5, 650.00),
('The Alchemist', 'Paulo Coelho', 'HarperOne', '978-0062315007', 'Fiction', 7, 295.00),
('Sapiens', 'Yuval Noah Harari', 'Harper', '978-0062316097', 'Non-Fiction', 4, 550.00),
('Educated', 'Tara Westover', 'Random House', '978-0399590504', 'Biography', 3, 480.00),
('The Da Vinci Code', 'Dan Brown', 'Doubleday', '978-0385504201', 'Mystery', 5, 420.00),
('Think Like a Monk', 'Jay Shetty', 'Simon & Schuster', '978-1982134488', 'Self-Help', 6, 399.00),
('Atomic Habits', 'James Clear', 'Avery', '978-0735211292', 'Self-Help', 8, 425.00);
```

#### Insert Members
```sql
INSERT INTO Members (Name, Email, Phone, Address, Join_Date, Membership_Type) VALUES
('Rahul Sharma', 'rahul.sharma@email.com', '9876543210', '123 MG Road, Delhi', '2023-01-15', 'Premium'),
('Priya Patel', 'priya.patel@email.com', '9876543211', '456 Park Street, Mumbai', '2023-02-20', 'Standard'),
('Amit Kumar', 'amit.kumar@email.com', '9876543212', '789 Brigade Road, Bangalore', '2023-03-10', 'Premium'),
('Sneha Singh', 'sneha.singh@email.com', '9876543213', '321 Anna Salai, Chennai', '2023-04-05', 'Standard'),
('Vikram Reddy', 'vikram.reddy@email.com', '9876543214', '654 FC Road, Pune', '2023-05-12', 'Premium'),
('Anjali Gupta', 'anjali.gupta@email.com', '9876543215', '987 Park Road, Kolkata', '2023-06-18', 'Standard'),
('Rohan Mehta', 'rohan.mehta@email.com', '9876543216', '159 Marine Drive, Mumbai', '2023-07-22', 'Student'),
('Kavita Joshi', 'kavita.joshi@email.com', '9876543217', '753 Residency Road, Jaipur', '2023-08-30', 'Premium'),
('Arjun Iyer', 'arjun.iyer@email.com', '9876543218', '852 MG Road, Hyderabad', '2023-09-14', 'Standard'),
('Pooja Nair', 'pooja.nair@email.com', '9876543219', '951 Church Street, Kochi', '2023-10-20', 'Student');
```

#### Insert Staff
```sql
INSERT INTO Staff (Name, Position, Email, Phone, Salary, Join_Date) VALUES
('Mr. Rajesh Kumar', 'Head Librarian', 'rajesh.kumar@library.com', '9123456780', 45000.00, '2020-01-10'),
('Ms. Sunita Verma', 'Assistant Librarian', 'sunita.verma@library.com', '9123456781', 32000.00, '2021-03-15'),
('Mr. Anil Desai', 'Librarian', 'anil.desai@library.com', '9123456782', 35000.00, '2020-06-20'),
('Ms. Meena Shah', 'Library Assistant', 'meena.shah@library.com', '9123456783', 25000.00, '2022-01-05'),
('Mr. Suresh Pillai', 'Librarian', 'suresh.pillai@library.com', '9123456784', 33000.00, '2021-09-12');
```

#### Insert Issue Details
```sql
INSERT INTO Issue_Details (Book_ID, Member_ID, Issue_Date, Due_Date, Return_Date, Fine_Amount) VALUES
(1, 1, '2024-01-10', '2024-01-24', '2024-01-22', 0.00),
(3, 2, '2024-01-12', '2024-01-26', '2024-01-28', 20.00),
(5, 3, '2024-01-15', '2024-01-29', '2024-01-27', 0.00),
(7, 4, '2024-01-18', '2024-02-01', NULL, 0.00),
(2, 5, '2024-01-20', '2024-02-03', '2024-02-05', 20.00),
(6, 6, '2024-01-22', '2024-02-05', NULL, 0.00),
(4, 7, '2024-01-25', '2024-02-08', '2024-02-06', 0.00),
(8, 8, '2024-01-28', '2024-02-11', NULL, 0.00),
(9, 1, '2024-02-01', '2024-02-15', '2024-02-14', 0.00),
(10, 2, '2024-02-03', '2024-02-17', NULL, 0.00),
(11, 9, '2024-02-05', '2024-02-19', '2024-02-18', 0.00),
(12, 10, '2024-02-08', '2024-02-22', NULL, 0.00),
(13, 3, '2024-02-10', '2024-02-24', '2024-02-23', 0.00),
(14, 5, '2024-02-12', '2024-02-26', NULL, 0.00),
(15, 7, '2024-02-14', '2024-02-28', '2024-03-02', 40.00);
```

##  SQL Queries

### Query Categories

This project includes **30 comprehensive SQL queries** organized into 8 categories:

1. [Basic SELECT Queries](#1-basic-select-queries) (3 queries)
2. [Filtering with WHERE](#2-filtering-with-where-clause) (4 queries)
3. [Sorting and Ordering](#3-sorting-and-ordering) (3 queries)
4. [Aggregate Functions](#4-aggregate-functions) (4 queries)
5. [GROUP BY and HAVING](#5-group-by-and-having) (4 queries)
6. [JOIN Operations](#6-join-operations) (3 queries)
7. [Subqueries](#7-subqueries) (2 queries)
8. [Advanced Queries](#8-advanced-queries) (3 queries)

---

##  Basic SELECT Queries

### Query 1: Display all books in the library
```sql
SELECT * FROM Books;
```
**Purpose**: Retrieve complete book inventory with all details.

### Query 2: Display all member names and their email addresses
```sql
SELECT Name, Email FROM Members;
```
**Purpose**: Get a quick list of all members with contact information.

### Query 3: Display staff names and their positions
```sql
SELECT Name, Position FROM Staff;
```
**Purpose**: View all staff members and their roles in the library.

---

##  Filtering with WHERE Clause

### Query 4: Display all books in the "Fiction" category
```sql
SELECT Title, Author, Price 
FROM Books 
WHERE Category = 'Fiction';
```
**Output Example**:
| Title | Author | Price |
|-------|--------|-------|
| The Great Gatsby | F. Scott Fitzgerald | 299.00 |
| To Kill a Mockingbird | Harper Lee | 350.00 |
| The Catcher in the Rye | J.D. Salinger | 320.00 |
| The Alchemist | Paulo Coelho | 295.00 |

### Query 5: Find all books with price greater than 400
```sql
SELECT Title, Author, Price 
FROM Books 
WHERE Price > 400;
```

### Query 6: Display members with "Premium" membership
```sql
SELECT Name, Email, Membership_Type 
FROM Members 
WHERE Membership_Type = 'Premium';
```

### Query 7: Find books with quantity less than 5
```sql
SELECT Title, Author, Quantity 
FROM Books 
WHERE Quantity < 5;
```

---

## Sorting and Ordering

### Query 8: Display all books sorted by price (descending)
```sql
SELECT Title, Author, Price 
FROM Books 
ORDER BY Price DESC;
```

### Query 9: Display members sorted alphabetically by name
```sql
SELECT Name, Email, Membership_Type 
FROM Members 
ORDER BY Name ASC;
```

### Query 10: Display staff sorted by salary (descending)
```sql
SELECT Name, Position, Salary 
FROM Staff 
ORDER BY Salary DESC;
```

---

##  Aggregate Functions

### Query 11: Find books with price between 300 and 500
```sql
SELECT Title, Author, Price 
FROM Books 
WHERE Price BETWEEN 300 AND 500;
```

### Query 12: Display books in specific categories
```sql
SELECT Title, Author, Category 
FROM Books 
WHERE Category IN ('Fiction', 'Fantasy', 'Mystery');
```

### Query 13: Find books whose title starts with "The"
```sql
SELECT Title, Author 
FROM Books 
WHERE Title LIKE 'The%';
```

### Query 14: Find members whose name contains "Kumar"
```sql
SELECT Name, Email 
FROM Members 
WHERE Name LIKE '%Kumar%';
```

---

## 5️⃣ GROUP BY and HAVING

### Query 15: Count total number of books
```sql
SELECT COUNT(*) AS Total_Books 
FROM Books;
```

### Query 16: Find the average price of all books
```sql
SELECT AVG(Price) AS Average_Price 
FROM Books;
```

### Query 17: Find maximum and minimum book prices
```sql
SELECT MAX(Price) AS Max_Price, MIN(Price) AS Min_Price 
FROM Books;
```

### Query 18: Calculate total quantity of all books
```sql
SELECT SUM(Quantity) AS Total_Quantity 
FROM Books;
```

### Query 19: Count books in each category
```sql
SELECT Category, COUNT(*) AS Book_Count 
FROM Books 
GROUP BY Category;
```
**Output Example**:
| Category | Book_Count |
|----------|-----------|
| Fiction | 4 |
| Fantasy | 2 |
| Self-Help | 2 |
| Computer Science | 1 |

### Query 20: Count members by membership type
```sql
SELECT Membership_Type, COUNT(*) AS Member_Count 
FROM Members 
GROUP BY Membership_Type;
```

### Query 21: Find categories with more than 1 book
```sql
SELECT Category, COUNT(*) AS Book_Count 
FROM Books 
GROUP BY Category 
HAVING COUNT(*) > 1;
```

### Query 22: Calculate total fine collected from each member
```sql
SELECT Member_ID, SUM(Fine_Amount) AS Total_Fine 
FROM Issue_Details 
GROUP BY Member_ID 
HAVING SUM(Fine_Amount) > 0;
```

---

##  JOIN Operations

### Query 23: Display issued books with member details
```sql
SELECT i.Issue_ID, b.Title, m.Name, i.Issue_Date, i.Due_Date 
FROM Issue_Details i 
INNER JOIN Books b ON i.Book_ID = b.Book_ID 
INNER JOIN Members m ON i.Member_ID = m.Member_ID;
```
**Output Example**:
| Issue_ID | Title | Name | Issue_Date | Due_Date |
|----------|-------|------|------------|----------|
| 1 | The Great Gatsby | Rahul Sharma | 2024-01-10 | 2024-01-24 |
| 2 | 1984 | Priya Patel | 2024-01-12 | 2024-01-26 |

### Query 24: Display books that have never been issued
```sql
SELECT b.Title, b.Author, b.Category 
FROM Books b 
LEFT JOIN Issue_Details i ON b.Book_ID = i.Book_ID 
WHERE i.Issue_ID IS NULL;
```

### Query 25: Show currently issued books (not yet returned)
```sql
SELECT b.Title, m.Name AS Member_Name, i.Issue_Date, i.Due_Date 
FROM Issue_Details i 
INNER JOIN Books b ON i.Book_ID = b.Book_ID 
INNER JOIN Members m ON i.Member_ID = m.Member_ID 
WHERE i.Return_Date IS NULL;
```

---

##  Subqueries

### Query 26: Find books with price higher than average
```sql
SELECT Title, Author, Price 
FROM Books 
WHERE Price > (SELECT AVG(Price) FROM Books);
```

### Query 27: Find members who have issued more than 1 book
```sql
SELECT Name, Email 
FROM Members 
WHERE Member_ID IN (
    SELECT Member_ID 
    FROM Issue_Details 
    GROUP BY Member_ID 
    HAVING COUNT(*) > 1
);
```

---

## 8️⃣ Advanced Queries

### Query 28: Calculate total revenue from fines by membership type
```sql
SELECT m.Membership_Type, SUM(i.Fine_Amount) AS Total_Fine 
FROM Issue_Details i 
INNER JOIN Members m ON i.Member_ID = m.Member_ID 
GROUP BY m.Membership_Type;
```

### Query 29: Find the most expensive book in each category
```sql
SELECT Category, Title, Author, Price 
FROM Books b1 
WHERE Price = (
    SELECT MAX(Price) 
    FROM Books b2 
    WHERE b1.Category = b2.Category
) 
ORDER BY Category;
```

### Query 30: Complete member activity report
```sql
SELECT 
    m.Name AS Member_Name,
    m.Membership_Type,
    b.Title AS Book_Title,
    b.Author,
    i.Issue_Date,
    i.Due_Date,
    i.Return_Date,
    CASE 
        WHEN i.Return_Date IS NULL THEN 'Not Returned'
        WHEN i.Return_Date <= i.Due_Date THEN 'On Time'
        ELSE 'Late Return'
    END AS Return_Status,
    i.Fine_Amount
FROM Issue_Details i
INNER JOIN Members m ON i.Member_ID = m.Member_ID
INNER JOIN Books b ON i.Book_ID = b.Book_ID
ORDER BY i.Issue_Date DESC
LIMIT 10;
```

---

## Sample Outputs

### Books by Category
```
┌──────────────────┬────────────┐
│ Category         │ Book_Count │
├──────────────────┼────────────┤
│ Fiction          │ 4          │
│ Fantasy          │ 2          │
│ Self-Help        │ 2          │
│ Computer Science │ 1          │
│ Programming      │ 1          │
└──────────────────┴────────────┘
```

### Members by Type
```
┌──────────────────┬──────────────┐
│ Membership_Type  │ Member_Count │
├──────────────────┼──────────────┤
│ Premium          │ 4            │
│ Standard         │ 4            │
│ Student          │ 2            │
└──────────────────┴──────────────┘
```

### Currently Issued Books
```
┌───────────────────────────┬───────────────┬────────────┬────────────┐
│ Title                     │ Member_Name   │ Issue_Date │ Due_Date   │
├───────────────────────────┼───────────────┼────────────┼────────────┤
│ The Hobbit                │ Sneha Singh   │ 2024-01-18 │ 2024-02-01 │
│ Harry Potter              │ Anjali Gupta  │ 2024-01-22 │ 2024-02-05 │
│ Introduction to Algorithms│ Kavita Joshi  │ 2024-01-28 │ 2024-02-11 │
└───────────────────────────┴───────────────┴────────────┴────────────┘
```

##  Technologies Used

- **Database**: MySQL 8.0+
- **Server**: XAMPP (Apache + MySQL)
- **Query Tool**: MySQL Command Line / phpMyAdmin / MySQL Workbench
- **Documentation**: Markdown

##  Future Enhancements

- [ ] Implement book reservation system
- [ ] Add automatic fine calculation based on days overdue
- [ ] Create views for commonly used reports
- [ ] Add stored procedures for complex operations
- [ ] Implement triggers for automatic quantity updates
- [ ] Add book rating and review system
- [ ] Create dashboard with analytics
- [ ] Implement user authentication system

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

##  License

This project is open source and available under the [MIT License](LICENSE).

##  Author

**Your Name**
- GitHub: msp2946-ss(https://github.com/msp2946-ss/)
- Email: mishrajishreyanshpratap@gmail.com

##  Acknowledgments

- Thanks to my DBMS professor for guidance
- MySQL documentation for reference
- All contributors who helped improve this project

---

##  Contact & Support

If you have any questions or need support, please:
- Open an issue on GitHub
- Email: mishrajishreyanshpratap@gmail.com
- Create a discussion in the repository

---

** If you found this project helpful, please give it a star!**

---

###  Quick Links

- [Download XAMPP](https://www.apachefriends.org/)
- [MySQL Documentation](https://dev.mysql.com/doc/)
- [SQL Tutorial](https://www.w3schools.com/sql/)

---

**Last Updated**: February 2026
**Version**: 1.0.0
**Status**: Complete and Ready for Use
