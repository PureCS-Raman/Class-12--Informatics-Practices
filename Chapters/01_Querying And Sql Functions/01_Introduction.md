# Chapter 1: Querying and SQL Functions

## Topic 1.1 – Introduction

**Subject:** Informatics Practices  
**Class:** XII  
**Board:** CBSE

---

## 1. Learning Objectives

After completing this topic, students will be able to:

1. Understand the purpose of SQL in database management.
2. Understand the CARSHOWROOM database used in NCERT.
3. Identify the four relations (tables) in the database.
4. Understand the structure of each table.
5. Identify common columns connecting different tables.
6. Understand the basic purpose of single-row and multiple-row functions.

---

## 2. Introduction

In Class XI, we studied the basic concepts of databases and learned how to create databases using **MySQL**.

We also learned how to:

- Create databases and tables.
- Insert records into tables.
- Update existing records.
- Delete records.
- Retrieve information using SQL queries.

In Class XII, we will learn more SQL commands that are required to perform different types of queries in a database.

The important concepts covered in this chapter are:

1. **Single Row Functions**
2. **Multiple Row Functions**
3. Arranging records in ascending or descending order.
4. Grouping records based on certain criteria.
5. Working with multiple tables using SQL.

### Why do we need SQL functions?

Suppose a company maintains the salary details of 100 employees.

The company may need to:

- Calculate the average salary.
- Find the highest salary.
- Find the lowest salary.
- Calculate the total salary expenditure.
- Display employee names in uppercase.
- Extract the year from a date.

Instead of performing these calculations manually, we can use SQL functions.

SQL functions make database operations easier and faster.

---

## 3. Understanding the CARSHOWROOM Database

NCERT uses an example of a car showroom to explain SQL queries and functions.

Let us create a database named **CARSHOWROOM**.

The database maintains information about:

- Cars available in the showroom.
- Customers purchasing cars.
- Sales transactions.
- Employees working in the showroom.

The CARSHOWROOM database contains four relations (tables).

| S.No. | Table Name | Purpose |
|---|---|---|
| 1 | INVENTORY | Stores information about cars available in the showroom. |
| 2 | CUSTOMER | Stores information about customers. |
| 3 | SALE | Stores information about cars sold by the showroom. |
| 4 | EMPLOYEE | Stores information about employees working in the showroom. |

### Important Terminology

<u>**Relation:**</u> A relation is another name for a table in a relational database.

<u>**Record:**</u> A record represents a row in a table.

<u>**Field:**</u> A field represents a column in a table.

<u>**Database:**</u> An organised collection of related data.

---

## 4. CARSHOWROOM Database Schema

Before understanding the individual tables, let us understand their structure.

The following diagram represents **Figure 1.1 of the NCERT textbook (Page 2)**.

### 4.1 Schema Diagram

```mermaid
flowchart TB

    subgraph TOP[" "]
        direction LR

        I["INVENTORY<br/><br/>CarID<br/>CarName<br/>Price<br/>Model<br/>YearManufacture<br/>FuelType"]

        C["CUSTOMER<br/><br/>CustID<br/>CustName<br/>CustAdd<br/>Phone<br/>Email"]
    end

    S["SALE<br/><br/>InvoiceNo<br/>CarID<br/>CustID<br/>SaleDate<br/>PaymentMode<br/>EmpID<br/>SalePrice"]

    E["EMPLOYEE<br/><br/>EmpID<br/>EmpName<br/>DOB<br/>DOJ<br/>Designation<br/>Salary"]

    S -->|"CarID"| I
    S -->|"CustID"| C
    S -->|"EmpID"| E

    style I fill:#e8f4ff,stroke:#555,stroke-width:1px
    style C fill:#e8f4ff,stroke:#555,stroke-width:1px
    style S fill:#fff2cc,stroke:#555,stroke-width:1px
    style E fill:#e8f4ff,stroke:#555,stroke-width:1px
```

**Note:** The diagram represents the connections shown in NCERT Figure 1.1. The arrows point from the corresponding columns in SALE towards the matching columns in the other tables.

### 4.2 Understanding the Relationships

There are three important connections in the CARSHOWROOM database.

| Tables Connected | Common Column |
|---|---|
| INVENTORY and SALE | CarID |
| CUSTOMER and SALE | CustID |
| EMPLOYEE and SALE | EmpID |

Let's understand each relationship.

**1. INVENTORY and SALE**

Both tables contain the column **CarID**.

- INVENTORY.CarID identifies a car available in the showroom.
- SALE.CarID identifies the car sold to a customer.

**2. CUSTOMER and SALE**

Both tables contain the column **CustID**.

- CUSTOMER.CustID identifies a customer.
- SALE.CustID identifies the customer who purchased the car.

**3. EMPLOYEE and SALE**

Both tables contain the column **EmpID**.

- EMPLOYEE.EmpID identifies an employee.
- SALE.EmpID identifies the employee who handled the sale.

### Remember for Examination

- **CarID** connects INVENTORY and SALE.
- **CustID** connects CUSTOMER and SALE.
- **EmpID** connects EMPLOYEE and SALE.

The SALE table contains information that connects the car, customer and employee involved in a transaction.

---

# 5. Understanding Individual Tables

Now let us understand each table separately.

## 5.1 INVENTORY Table

The INVENTORY table stores information about every car available in the showroom.

### Table Structure

| Column Name | Description |
|---|---|
| CarID | Identification number of the car |
| CarName | Name of the car |
| Price | Price of the car |
| Model | Model of the car |
| YearManufacture | Year in which the car was manufactured |
| FuelType | Type of fuel used by the car |

### Sample Records

The following records are taken from NCERT Table 1.1.

| CarId | CarName | Price | Model | YearManufacture | Fueltype |
|---|---|---:|---|---:|---|
| D001 | Car1 | 582613.00 | LXI | 2017 | Petrol |
| D002 | Car1 | 673112.00 | VXI | 2018 | Petrol |
| B001 | Car2 | 567031.00 | Sigma1.2 | 2019 | Petrol |
| B002 | Car2 | 647858.00 | Delta1.2 | 2018 | Petrol |
| E001 | Car3 | 355205.00 | 5 STR STD | 2017 | CNG |
| E002 | Car3 | 654914.00 | CARE | 2018 | CNG |
| S001 | Car4 | 514000.00 | LXI | 2017 | Petrol |
| S002 | Car4 | 614000.00 | VXI | 2018 | Petrol |

**Observation:**

- There are six columns in the INVENTORY table.
- There are eight records in the table.
- CarID identifies the car.

---

## 5.2 CUSTOMER Table

The CUSTOMER table stores personal and contact information about customers.

### Table Structure

| Column Name | Description |
|---|---|
| CustID | Unique customer identification |
| CustName | Name of the customer |
| CustAdd | Address of the customer |
| Phone | Contact number |
| Email | Email address |

### Sample Records

The following records are taken from NCERT Table 1.2.

| CustId | CustName | CustAdd | Phone | Email |
|---|---|---|---|---|
| C0001 | AmitSaha | L-10, Pitampura | 4564587852 | amitsaha2@gmail.com |
| C0002 | Rehnuma | J-12, SAKET | 5527688761 | rehnuma@hotmail.com |
| C0003 | CharviNayyar | 10/9, FF, Rohini | 6811635425 | charvi123@yahoo.com |
| C0004 | Gurpreet | A-10/2, SF, MayurVihar | 3511056125 | gur_singh@yahoo.com |

**Observation:**

- There are five columns.
- There are four customer records.
- CustID identifies each customer.

---

## 5.3 SALE Table

The SALE table stores information about cars sold by the showroom.

It maintains details of the customer, car, employee and payment involved in each sale.

### Table Structure

| Column Name | Description |
|---|---|
| InvoiceNo | Invoice number |
| CarID | Identification of the car sold |
| CustID | Identification of the customer |
| SaleDate | Date of sale |
| PaymentMode | Mode of payment |
| EmpID | Employee identification |
| SalePrice | Selling price of the car |

### Sample Records

The following records are taken from NCERT Table 1.3.

| InvoiceNo | CarId | CustId | SaleDate | PaymentMode | EmpID | SalePrice |
|---|---|---|---|---|---|---:|
| I00001 | D001 | C0001 | 2019-01-24 | Credit Card | E004 | 613247.00 |
| I00002 | S001 | C0002 | 2018-12-12 | Online | E001 | 590321.00 |
| I00003 | S002 | C0004 | 2019-01-25 | Cheque | E010 | 604000.00 |
| I00004 | D002 | C0001 | 2018-10-15 | Bank Finance | E007 | 659982.00 |
| I00005 | E001 | C0003 | 2018-12-20 | Credit Card | E002 | 369310.00 |
| I00006 | S002 | C0002 | 2019-01-30 | Bank Finance | E007 | 620214.00 |

**Observation:**

- There are seven columns.
- There are six sale records.
- CarID, CustID and EmpID connect SALE with the other three tables.

---

## 5.4 EMPLOYEE Table

The EMPLOYEE table stores information about employees working in the showroom.

### Table Structure

| Column Name | Description |
|---|---|
| EmpID | Employee identification |
| EmpName | Employee name |
| DOB | Date of birth |
| DOJ | Date of joining |
| Designation | Employee designation |
| Salary | Employee salary |

### Sample Records

The following records are taken from NCERT Table 1.4.

| EmpID | EmpName | DOB | DOJ | Designation | Salary |
|---|---|---|---|---|---:|
| E001 | Rushil | 1994-07-10 | 2017-12-12 | Salesman | 25550 |
| E002 | Sanjay | 1990-03-12 | 2016-06-05 | Salesman | 33100 |
| E003 | Zohar | 1975-08-30 | 1999-01-08 | Peon | 20000 |
| E004 | Arpit | 1989-06-06 | 2010-12-02 | Salesman | 39100 |
| E006 | Sanjucta | 1985-11-03 | 2012-07-01 | Receptionist | 27350 |
| E007 | Mayank | 1993-04-03 | 2017-01-01 | Salesman | 27352 |
| E010 | Rajkumar | 1987-02-26 | 2013-10-23 | Salesman | 31111 |

**Observation:**

- There are six columns.
- There are seven employee records.
- EmpID identifies each employee.

---

# 6. Introduction to SQL Functions

In this chapter, we will learn about SQL functions.

A <u>**Function**</u> is used to perform a particular task and returns zero or more values as a result.

Functions are useful while writing SQL queries.

Functions can be applied to work on:

1. A single record (row).
2. Multiple records (rows).

Depending on their application, SQL functions are categorised into two types:

### 6.1 Types of SQL Functions

| Type | Description |
|---|---|
| **Single Row Functions** | Applied to a single value and return a single value. |
| **Aggregate Functions** | Applied to multiple rows and return a single result for the group. |

### A. Single Row Functions

These are also known as <u>**Scalar Functions**</u>.

Single Row Functions are applied to a single value and return a single value.

Examples:

- POWER()
- ROUND()
- MOD()
- UCASE()
- LCASE()
- LENGTH()
- NOW()
- YEAR()

Example:

```sql
SELECT POWER(2,3);
```

Output:

```text
8
```

Explanation:

POWER(2,3) calculates 2 raised to the power 3.

2 × 2 × 2 = 8

### B. Aggregate Functions

Aggregate Functions operate on multiple records and return an aggregated result.

Examples:

- SUM()
- AVG()
- MIN()
- MAX()
- COUNT()

Example:

```sql
SELECT AVG(Salary)
FROM EMPLOYEE;
```

This query calculates the average salary of all employees in the EMPLOYEE table.

We will study these functions in detail in the upcoming sections.

---

# 7. Important Points for CBSE Examination

1. The database used in the NCERT example is **CARSHOWROOM**.
2. CARSHOWROOM contains four relations:
   - INVENTORY
   - CUSTOMER
   - SALE
   - EMPLOYEE
3. The INVENTORY table stores car details.
4. The CUSTOMER table stores customer details.
5. The SALE table stores transaction details.
6. The EMPLOYEE table stores employee details.
7. **CarID** connects INVENTORY and SALE.
8. **CustID** connects CUSTOMER and SALE.
9. **EmpID** connects EMPLOYEE and SALE.
10. Single Row Functions are also known as Scalar Functions.
11. SQL functions are classified into Single Row Functions and Aggregate Functions.

---

# 8. Examination Practice Questions

## A. Multiple Choice Questions (MCQs)

**Q1. Which database is used in the NCERT example of Chapter 1?**

1. SCHOOL
2. CARSHOWROOM
3. BANK
4. HOSPITAL

**Answer:** 2. CARSHOWROOM

**Q2. How many relations are present in the CARSHOWROOM database?**

1. Two
2. Three
3. Four
4. Five

**Answer:** 3. Four

**Q3. Which table stores information about cars available in the showroom?**

1. CUSTOMER
2. SALE
3. EMPLOYEE
4. INVENTORY

**Answer:** 4. INVENTORY

**Q4. Which column connects the CUSTOMER and SALE tables?**

1. CarID
2. CustID
3. EmpID
4. InvoiceNo

**Answer:** 2. CustID

**Q5. Which of the following is a Single Row Function?**

1. SUM()
2. AVG()
3. ROUND()
4. COUNT()

**Answer:** 3. ROUND()

**Q6. Single Row Functions are also known as:**

1. Aggregate Functions
2. Scalar Functions
3. Group Functions
4. Mathematical Functions

**Answer:** 2. Scalar Functions

**Q7. Which column connects the EMPLOYEE and SALE tables?**

1. EmpID
2. CustID
3. CarID
4. SaleDate

**Answer:** 1. EmpID

## B. Short Answer Questions

**Q1. What is a relation in a relational database?**

**Answer:**

A relation is a table consisting of rows and columns in a relational database.

**Q2. Name the four relations present in the CARSHOWROOM database.**

**Answer:**

1. INVENTORY
2. CUSTOMER
3. SALE
4. EMPLOYEE

**Q3. What is the purpose of the SALE table?**

**Answer:**

The SALE table stores information about sales transactions, including invoice number, car ID, customer ID, sale date, payment mode, employee ID and selling price.

**Q4. Differentiate between Single Row Functions and Aggregate Functions.**

**Answer:**

| Single Row Functions | Aggregate Functions |
|---|---|
| Operate on a single value. | Operate on multiple rows. |
| Return a single result for each input value. | Return an aggregated result. |
| Also known as Scalar Functions. | Also known as Multiple Row Functions. |
| Example: ROUND(), POWER() | Example: SUM(), AVG() |

**Q5. What is the purpose of SQL functions?**

**Answer:**

SQL functions are used to perform specific operations such as mathematical calculations, string manipulation, date processing and data aggregation.

**Q6. Which columns connect the SALE table with the other three tables?**

**Answer:**

- CarID connects SALE with INVENTORY.
- CustID connects SALE with CUSTOMER.
- EmpID connects SALE with EMPLOYEE.

## C. Application-Based Questions

**Q1. A car showroom wants to find the salary of all employees. Which table should be accessed?**

**Answer:** EMPLOYEE

**Q2. A manager wants to identify the customer who purchased a particular car. Which two tables should be accessed?**

**Answer:** CUSTOMER and SALE.

**Q3. A showroom manager wants to find the name of the employee who handled a particular sale. Which two tables should be accessed?**

**Answer:** SALE and EMPLOYEE.

**Q4. A showroom wants to calculate the average salary of its employees. Which SQL function can be used?**

**Answer:** AVG()

**Q5. Which SQL function can be used to calculate the highest employee salary?**

**Answer:** MAX()

---

# 9. Quick Revision – One-Minute Summary

| Topic | Important Information |
|---|---|
| Database Name | CARSHOWROOM |
| Total Relations | 4 |
| First Relation | INVENTORY |
| Second Relation | CUSTOMER |
| Third Relation | SALE |
| Fourth Relation | EMPLOYEE |
| INVENTORY and SALE | CarID |
| CUSTOMER and SALE | CustID |
| EMPLOYEE and SALE | EmpID |
| Single Row Functions | Also called Scalar Functions |
| Aggregate Functions | Work on multiple rows |
| Example of Single Row Function | ROUND() |
| Example of Aggregate Function | AVG() |

---

## 10. Self-Assessment

Before moving to the next topic, make sure you can answer these questions:

- [ ] Can I explain what a database and relation are?
- [ ] Can I name all four tables in CARSHOWROOM?
- [ ] Can I explain the purpose of each table?
- [ ] Can I identify the common columns between the tables?
- [ ] Can I differentiate between Single Row and Aggregate Functions?
- [ ] Can I identify examples of SQL functions?

---

## Next Topic

**Topic 1.2 – Functions in SQL**

In the next topic, we will study:

1. Single Row Functions.
2. Numeric Functions.
3. String Functions.
4. Date and Time Functions.
5. Aggregate Functions.

We will understand each function with its syntax, NCERT examples, SQL queries, expected outputs and CBSE examination questions.
