# 📘 Database (DBMS) – Full Notes

## 📌 What is a Database?

A **database** is a structured collection of data stored electronically that allows efficient storage, retrieval, and manipulation of information. :contentReference[oaicite:0]{index=0}  

- It acts as a **centralized repository** where multiple users or applications can access and manage data.
- Data can be:
  - Raw (unorganized)
  - Processed (organized and meaningful)

👉 Example:
Bank system storing customer details, transactions, and balances.

---

## 📌 Why Databases are Important?

Databases are essential in modern systems because they:

- **Handle large-scale data efficiently**
- **Ensure data integrity** (accuracy and consistency)
- **Provide security** (access control, authentication)
- **Support analytics and decision-making**
- **Allow multiple users to access data simultaneously**

👉 Used in:
- Banking systems
- Reservation systems
- Inventory management
- Social media platforms :contentReference[oaicite:1]{index=1}  

---

## 📌 What is DBMS?

A **DBMS (Database Management System)** is software that manages databases and acts as an interface between users and data. :contentReference[oaicite:2]{index=2}  

### 🔹 Functions of DBMS:
- Store data
- Retrieve data
- Update data
- Delete data
- Maintain security

👉 Examples:
MySQL, Oracle, PostgreSQL :contentReference[oaicite:3]{index=3}  

---

## ⚙️ Working of Database System

- Data is stored in structured or unstructured formats.
- Users interact with DB using queries (SQL).
- DBMS processes queries and returns results.

### 🔄 Flow:
User → DBMS → Database → Result  

- DBMS acts as a **middle layer** between user and database. :contentReference[oaicite:4]{index=4}  

---

## 🧩 Basic Concepts of Database

### 1. Data
- The actual information stored in the database, such as text, numbers, images, or files.

### 2. Schema
- The structural blueprint that defines how data is organized—tables, fields, data types, and relationships.

### 3. Database System
- DBMS: The software that manages database operations like storage, retrieval, and security (e.g., MySQL, Oracle).

### 4. Queries
- Instructions (usually SQL) used to retrieve or manipulate data within the database.

### 5. Users
- People or systems that interact with the database, each with specific roles and access permissions.

👉 It helps in **record keeping and management**. :contentReference[oaicite:5]{index=5}  

---

## 🧱 Features of Database

- **Data Independence** → Changes in structure don’t affect users
- **Data Integrity** → Ensures accuracy
- **Security** → Controlled access
- **Concurrency Control** → Multiple users can work together
- **Backup & Recovery** → Data protection from failure

---

## 🗂️ Types of Databases

Databases are classified based on structure and usage. :contentReference[oaicite:6]{index=6}  

### 1. Relational Database (RDBMS)
Relational databases organize data into tables made up of rows (records) and columns (fields). They use schemas (blueprints) to define how data is structured and how different tables relate to each other.

  - Strict schema-based structure.
  - Primary Keys (unique IDs) and Foreign Keys (relationships between tables).
  - Strong ACID compliance (Atomicity, Consistency, Isolation, Durability).
  - Ideal for structured data.

👉 Example:
MySQL, PostgreSQL, Oracle, Microsoft SQL Server. 

---

### 2. NoSQL Database
"NoSQL" stands for "Not Only SQL". These databases are designed to handle unstructured or semi-structured data, such as text, images, videos or sensor data. They don’t rely on the traditional table format.

-  Flexible data models (no fixed schema).
-  Scales horizontally for high-volume data.
-  Often optimized for specific use cases like graphs or time-series data.

#### Types:
- Document Databases – Store data as JSON-like documents. (Example: MongoDB)
- Key-Value Stores – Store simple key–value pairs for fast lookups. (Example: Redis)
- Columnar Databases – Store data by columns for analytics. (Example: Apache Cassandra)
- Graph Databases – Store nodes & relationships for connected data. (Example: Neo4j) 

---

### 3. Other Types (Advanced)
- **Hierarchical DB** → Tree structure
- **Network DB** → Graph-like structure
- **Object-Oriented DB** → Stores objects like programming
- **Distributed DB** → Data across multiple systems

---

## 🏗️ Database Schema

- Schema is the **structure or design of the database**
- Defines:
  - Tables
  - Fields
  - Relationships  

👉 Acts like a blueprint of the database. :contentReference[oaicite:7]{index=7}  

---

## 🧠 DBMS Architecture

Defines how users interact with the database.

### Types:
- 1-Tier → Direct access
- 2-Tier → Client-server
- 3-Tier → Web-based applications  

👉 Helps in:
- Performance improvement
- Security
- Data consistency :contentReference[oaicite:8]{index=8}  

---

## 🗣️ Database Languages

Used to interact with database:

- **DDL (Data Definition Language)**  
  → Create, modify tables  
  Example: CREATE, ALTER  

- **DML (Data Manipulation Language)**  
  → Insert, update, delete data  
  Example: INSERT, UPDATE  

- **DQL (Data Query Language)**  
  → Retrieve data  
  Example: SELECT  

- **DCL (Data Control Language)**  
  → Control access  
  Example: GRANT, REVOKE  

---

## 🔑 SQL (Structured Query Language)

- Standard language used in relational databases
- Used for:
  - Querying data
  - Updating data
  - Managing database  

---

## 🔒 Data Security in DBMS

- Authentication (login systems)
- Authorization (permissions)
- Encryption
- Backup & recovery  

👉 Ensures data is safe from unauthorized access.

---

## ⚡ Advantages of Database

- Efficient data management
- Reduced redundancy (no duplicate data)
- Improved security
- Faster data access
- Better decision-making  

---

## ❌ Disadvantages of Database

- Costly (hardware + software)
- Complex setup
- Requires skilled professionals
- Performance issues if not optimized  

---

## 📊 Real-World Applications

- Banking systems
- E-commerce platforms
- Social media apps
- Healthcare systems
- Government records  

---

## ✅ Final Summary

- A **database** is an organized collection of data.
- A **DBMS** is software that manages the database.
- Databases help in **efficient storage, retrieval, and security** of data.
- Types include:
  - Relational (SQL)
  - NoSQL
  - Hierarchical, Network, etc.
- DBMS provides:
  - Data integrity
  - Security
  - Multi-user access
- Used in almost every modern application.
