# 🗄️ Database-Fundamentals

A hands-on practice repository for mastering databases and SQL. This is where I build practical database skills through real-world exercises and projects.

## 🎯 Purpose

This repository focuses on **practicing database concepts** from fundamentals to advanced topics. Every concept is reinforced through SQL queries, database design exercises, and integration with C++ projects.

## 📚 Topics Covered

### **SQL Fundamentals**
- ✅ **Basic Queries** - SELECT, WHERE, ORDER BY, LIMIT
- ✅ **Filtering** - DISTINCT, AND, OR, NOT, IN, BETWEEN, LIKE
- ✅ **Joins** - INNER, LEFT, RIGHT, FULL, CROSS, SELF
- ✅ **Aggregation** - COUNT, SUM, AVG, MIN, MAX, GROUP BY, HAVING
- ✅ **Subqueries** - Nested queries, Correlated subqueries
- ✅ **Set Operations** - UNION, INTERSECT, EXCEPT

### **Database Design**
- ✅ **Normalization** - 1NF, 2NF, 3NF, BCNF
- ✅ **ER Diagrams** - Entity-Relationship modeling
- ✅ **Keys** - Primary, Foreign, Unique, Composite
- ✅ **Relationships** - One-to-One, One-to-Many, Many-to-Many
- ✅ **Constraints** - NOT NULL, UNIQUE, CHECK, DEFAULT

### **Advanced Topics**
- ✅ **Indexes** - Creating, Using, Performance impact
- ✅ **Views** - Creating and managing views
- ✅ **Stored Procedures** - Functions and procedures
- ✅ **Triggers** - BEFORE/AFTER INSERT/UPDATE/DELETE
- ✅ **Transactions** - ACID properties, BEGIN, COMMIT, ROLLBACK
- ✅ **Window Functions** - ROW_NUMBER, RANK, LAG, LEAD

### **Optimization**
- ✅ **Query Optimization** - EXPLAIN, Query plans
- ✅ **Indexing Strategies** - B-Tree, Hash indexes
- ✅ **Performance Tuning** - Identifying slow queries

### **C++ Integration**
- ✅ **Database Connectivity** - MySQL C++ Connector, SQLite
- ✅ **CRUD Operations** - Create, Read, Update, Delete
- ✅ **Prepared Statements** - SQL injection prevention
- ✅ **Connection Pooling** - Efficient resource management

## 📂 Repository Structure
```
Database-Fundamentals/
├── 01-SQL-Basics/
│   ├── select-queries/
│   ├── filtering/
│   └── exercises/
├── 02-Joins/
│   ├── inner-join/
│   ├── left-right-join/
│   ├── self-join/
│   └── practice-problems/
├── 03-Aggregation/
│   ├── group-by/
│   └── having-clause/
├── 04-Subqueries/
│   ├── nested-queries/
│   └── correlated/
├── 05-Database-Design/
│   ├── normalization/
│   ├── er-diagrams/
│   └── design-exercises/
├── 06-Advanced-SQL/
│   ├── indexes/
│   ├── views/
│   ├── stored-procedures/
│   └── triggers/
├── 07-Transactions/
│   └── acid-examples/
├── 08-Optimization/
│   ├── query-tuning/
│   └── indexing-strategies/
├── 09-Cpp-Integration/
│   ├── mysql-connector/
│   ├── sqlite-examples/
│   └── blog-system-db/
├── Practice-Projects/
│   ├── library-management/
│   ├── e-commerce-schema/
│   └── social-media-db/
└── README.md
```

## 🚀 Each Section Includes

- ✅ **Concept Explanation** - Theory and use cases
- ✅ **SQL Queries** - Multiple examples
- ✅ **Practice Problems** - 10-20 exercises per topic
- ✅ **Schema Design** - Real-world database designs
- ✅ **Performance Tips** - Best practices

## ✅ Learning Progress

| Topic             | SQL Practice | Design Exercises | Integration     |
|-------------------|--------------|------------------|-----------------|
| Basic Queries     | 0/30         | -                | -               |
| Joins             | 0/25         | -                | -               |
| Aggregation       | 0/20         | -                | -               |
| Subqueries        | 0/15         | -                | -               |
| Normalization     | 0/10         | 0/5              | -               |
| Indexes           | 0/10         | -                | -               |
| Stored Procedures | 0/8          | -                | -               |
| Transactions      | 0/10         | -                | -               |
| C++ Integration   | -            | -                | ⏳ Not Started |

## 🗃️ Sample Databases

Practice databases included:
- **Employees DB** - HR management (100+ records)
- **E-commerce DB** - Orders, Products, Customers
- **Library DB** - Books, Authors, Members, Loans
- **Social Media DB** - Users, Posts, Comments, Likes
- **Blog System DB** - Integration with Cpp-Evolution-Lab

## 🔨 Setup & Usage

### **PostgreSQL**
```bash
# Install PostgreSQL
sudo apt install postgresql postgresql-contrib

# Create database
createdb practice_db

# Run SQL file
psql practice_db < schema.sql
```

### **MySQL**
```bash
# Install MySQL
sudo apt install mysql-server

# Login
mysql -u root -p

# Create database
CREATE DATABASE practice_db;

# Import schema
mysql practice_db < schema.sql
```

### **SQLite** (Lightweight for learning)
```bash
# Install SQLite
sudo apt install sqlite3

# Create database
sqlite3 practice.db < schema.sql
```

## 📊 SQL Cheat Sheet

### **Common Patterns**
```sql
-- Find duplicates
SELECT column, COUNT(*) 
FROM table 
GROUP BY column 
HAVING COUNT(*) > 1;

-- Ranking
SELECT *, ROW_NUMBER() OVER (ORDER BY score DESC) as rank 
FROM students;

-- Cumulative sum
SELECT date, sales, SUM(sales) OVER (ORDER BY date) as running_total 
FROM orders;
```

## 🎓 Practice Routine

**Daily SQL Practice:**
- Write 10-15 queries covering different concepts
- Solve 5 problems from practice sets
- Design 1 mini database schema

**Weekly Projects:**
- Complete 1 full database design (e-commerce, social media, etc.)
- Optimize 5 slow queries
- Integrate database with a C++ mini-project

## 🔗 Integration Projects

**Planned C++ + Database Projects:**
1. **Blog System V6** - Migrate from file-based to PostgreSQL
2. **Task Manager** - Full CRUD with MySQL
3. **Student Management** - SQLite integration
4. **Inventory System** - Database-backed application

## 🔗 Related Projects

- [Cpp-Evolution-Lab](https://github.com/apdalah/Cpp-Evolution-Lab) - Blog System migration to database
- [Cpp-Skills-Forge](https://github.com/apdalah/Cpp-Skills-Forge) - C++ database connector practice

## 📖 Practice Philosophy

**Build Real Databases**: Instead of toy examples, practice with realistic schemas that mirror production systems. Focus on:
- Writing efficient queries
- Proper schema design
- Normalization without over-engineering
- Integration with real applications

---

**Status**: 🔄 Active Development  
**DBMS**: PostgreSQL, MySQL, SQLite  
**Focus**: SQL Mastery & Database Design  
**Integration**: C++ Projects
