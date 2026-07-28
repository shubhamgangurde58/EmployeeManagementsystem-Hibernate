# Employee Management System (Hibernate)

# About the Project

The **Employee Management System** is a Java-based console application developed during my BCA learning journey to understand **Hibernate ORM** and its integration with relational databases. The project demonstrates how Hibernate simplifies database operations by mapping Java objects to database tables.

This application performs basic **CRUD (Create, Read, Update, Delete)** operations on employee records while following a modular project structure using Maven.

# Project Objectives

* Learn Hibernate ORM fundamentals.
* Understand Object Relational Mapping (ORM).
* Perform CRUD operations using Hibernate.
* Configure Hibernate with MySQL.
* Gain practical experience with Maven-based Java projects.

# Features

* Add New Employee Record
* View Employee Details
* Update Existing Employee Record
* Delete Employee Record
* Hibernate Configuration using `hibernate.cfg.xml`
* Entity Mapping using Annotation
* Maven Project Structure

# Technologies Used

| Technology    | Purpose                   |
| ------------- | ------------------------- |
| Java          | Programming Language      |
| Hibernate ORM | Object Relational Mapping |
| MySQL         | Database                  |
| Maven         | Dependency Management     |
| Eclipse IDE   | Development Environment   |

# Project Architecture

```text
User
   │
   ▼
Java Application
   │
   ▼
Hibernate ORM
   │
   ▼
MySQL Database
```

Hibernate handles the communication between the Java application and the database by mapping Java entity classes to relational database tables.

# Project Structure

```text
EmployeeManagementSystem
│
├── src
│   ├── main
│   │   ├── java
│   │   │   └── com/shubham/EmployeeManagementSystem
│   │   │       ├── App.java
│   │   │       ├── EmployeeEntity.java
│   │   │       ├── HibernateUtil.java
│   │   │       ├── InsertRecord.java
│   │   │       ├── ShowRecord.java
│   │   │       ├── UpdateRecord.java
│   │   │       └── DeleteRecord.java
│   │   │
│   │   └── resources
│   │       └── hibernate.cfg.xml
│   │
│   └── test
│
├── pom.xml
└── README.md
```

# Application Workflow

1. Configure the database in `hibernate.cfg.xml`.
2. Start the application.
3. Hibernate creates a session using `HibernateUtil`.
4. Perform one of the CRUD operations:

   * Insert Employee
   * Display Employee
   * Update Employee
   * Delete Employee
5. Hibernate executes the corresponding SQL statements and updates the MySQL database.

# Hibernate Concepts Covered

* Hibernate Configuration
* SessionFactory
* Session Management
* Transactions
* Entity Mapping
* Annotation-Based Configuration
* CRUD Operations
* Maven Project Structure

# Getting Started

# Prerequisites

* Java JDK 8 or later
* MySQL Server
* Maven
* Eclipse IDE or IntelliJ IDEA

# Installation

1. Clone this repository.

```bash
git clone https://github.com/shubhamgangurde58/EmployeeManagementsystem-Hibernate.git
```

2. Create the required MySQL database.

3. Update the database configuration in `hibernate.cfg.xml`.

4. Import the project as a **Maven Project**.

5. Build the project.

```bash
mvn clean install
```

6. Run the required Java class (`InsertRecord`, `ShowRecord`, `UpdateRecord`, or `DeleteRecord`).
   
# Learning Outcomes

Through this project, I gained practical experience in:

* Hibernate ORM
* Object Relational Mapping (ORM)
* Entity Class Mapping
* Hibernate Session Management
* Transaction Management
* CRUD Operations
* Maven Project Management
* Database Connectivity

# Future Improvements

I plan to enhance this project by adding:

* Menu-Driven Console Interface
* Employee Search by ID
* Employee Search by Name
* Input Validation
* Logging Framework
* Exception Handling
* Spring Boot Integration
* REST API Development
* Web Interface using JSP & Servlets

# Author

**Shubham Santosh Gangurde**

BCA Student
Aspiring Java Full Stack Developer

GitHub: **https://github.com/shubhamgangurde58**

# Note

This project was developed as part of my BCA coursework to understand Hibernate ORM and database persistence in Java. It demonstrates the implementation of CRUD operations using Hibernate with a clean Maven project structure. The project helped me strengthen my understanding of ORM concepts and Java backend development.

If you find this repository useful, consider giving it a **Star** on GitHub.
