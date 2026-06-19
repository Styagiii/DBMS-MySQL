# 🗄️ SQL Lab Programs — Company Database

A collection of **12 MySQL lab programs** built on a classic `company_db` schema (`employee`, `department`, and `salgrade` tables), progressing from DDL basics all the way to correlated subqueries, JOINs, and advanced logic.

---

## 📁 Repository Structure

| File | Topic |
|------|-------|
| `program1.md` | Database Setup — DDL & DML (CREATE, INSERT, UPDATE, DELETE, ALTER, DROP) |
| `program2.md` | Basic Data Retrieval — Filtering, `IN`, `BETWEEN`, `LIKE`, `DISTINCT` |
| `program3.md` | Retrieval Set 2 — Sorting, NULL Handling, Computed Columns |
| `program4.md` | Retrieval Set 3 — Date Filters, Salary Computations (HRA/DA/PF), UPDATE |
| `program5.md` | Aggregate Functions (`COUNT`, `SUM`, `MAX`, `MIN`, `AVG`) & String Functions |
| `program6.md` | Date & Time Functions, `CASE` Expressions |
| `program7.md` | Advanced Aggregates — `GROUP BY`, Pivot Queries, Date Arithmetic |
| `program8.md` | JOINs — `INNER JOIN`, `SELF JOIN`, `LEFT JOIN`, multi-table queries |
| `program9.md` | Subqueries — Scalar, Correlated, `HAVING` with subquery |
| `program10.md` | `ANY` / `ALL` Operators, Multi-table JOINs, Grade-based Filtering |
| `program11.md` | Advanced Queries — Top-N, DELETE with JOIN, Correlated Subqueries |
| `program12.md` | Final Advanced Set — Complex Subqueries, `NOT IN`, Net Pay Logic |

---

## 🗃️ Database Schema

### `department`
| Column | Type | Constraint |
|--------|------|------------|
| `deptno` | INT(2) | PRIMARY KEY |
| `dname` | VARCHAR(15) | NOT NULL |

### `employee`
| Column | Type | Description |
|--------|------|-------------|
| `empno` | INT(4) | PRIMARY KEY |
| `ename` | VARCHAR(20) | Employee name |
| `job` | VARCHAR(20) | Job title |
| `mgr` | INT(4) | Manager's empno (Self-referencing) |
| `hiredate` | DATE | Date of joining |
| `sal` | DECIMAL(10,0) | Salary |
| `comm` | DECIMAL(7,0) | Commission (nullable) |
| `deptno` | INT(2) | FK → department |

### `salgrade`
| Column | Type | Description |
|--------|------|-------------|
| `grade` | INT | Grade number (1–5) |
| `losal` | INT | Minimum salary for this grade |
| `hisal` | INT | Maximum salary for this grade |

> `salgrade` is introduced in **program8** and used in programs 8–12.

---

## 📋 Program Summaries

### Program 1 — DDL & DML Basics
- Create `company_db`, `department`, and `employee` tables
- Insert 4 departments and 14 employees
- Create `employee_master` as a copy, apply DELETE / UPDATE / ALTER / DROP

### Program 2 — Basic Retrieval
- `DISTINCT` to remove duplicates
- `WHERE` with `AND`, `IN`, `NOT IN`, `BETWEEN`, `LIKE` (`M%`)
- Filter by department, job role, and salary range

### Program 3 — Retrieval Set 2
- `ORDER BY sal DESC` within a department
- `LIKE` with `_` wildcard for exact character positions
- `IS NOT NULL` and `IFNULL()` for commission handling
- Computed columns: `sal + IFNULL(comm,0)` and `sal * 12`

### Program 4 — Retrieval Set 3
- Date range filtering using `hiredate`
- `LENGTH()` for character-count conditions on names and salaries
- Salary breakdowns: HRA (15%), DA (10%), PF (5%), TotalSal
- `UPDATE` for conditional salary increment

### Program 5 — Aggregate & String Functions
- `COUNT(*)`, `SUM()`, `MAX()`, `MIN()`, `AVG()` — company-wide and per-job/dept
- `UPPER()`, `LOWER()`, `CONCAT()`, `LEFT()`, `SUBSTRING()`, `LENGTH()`
- Proper Case formatting using `CONCAT(UPPER(LEFT(...)), LOWER(SUBSTRING(...)))`

### Program 6 — Date & Time Functions
- `DATEDIFF()`, `TIMESTAMPDIFF()` for age in days/months
- `DATE_FORMAT()` for custom date display (e.g., *15th August Friday*)
- `DATE_ADD()`, `DATE_SUB()`, `CURDATE()`, `CURTIME()`
- `MONTH()`, `DAY()`, `YEAR()` for condition-based filtering
- `CASE` expression for department name display

### Program 7 — Advanced Aggregates & Pivot
- Days remaining in year via `MAKEDATE()`
- Salary range stats: MAX, MIN, difference
- **Pivot query**: salary per job × department using `SUM(CASE WHEN deptno = N ...)`
- **Yearly hire count** using conditional aggregation
- Last Sunday of any month using `LAST_DAY()` + `DAYOFWEEK()`
- `GROUP BY` for per-department and per-job totals

### Program 8 — JOINs (INNER, SELF, LEFT)
- Introduces `salgrade` table
- `INNER JOIN` employee ↔ department for dept names
- `SELF JOIN` on `employee` for manager–employee relationships
- `LEFT JOIN` with `IFNULL()` to handle employees without managers
- Multi-table JOIN: employee + department + salgrade + self-join

### Program 9 — Subqueries
- Scalar subqueries with `MAX()` for highest salary
- Nested subqueries comparing across job groups
- **Correlated subquery**: highest salary per department and per job
- Subquery with `department` table to filter by dept name/location
- `HAVING` with subquery to filter job groups by total salary

### Program 10 — `ANY` / `ALL` & Complex JOINs
- `ANY` — salary greater than at least one value in a set
- `ALL` — salary greater than every value in a set
- Grade-based filtering with `salgrade` BETWEEN join
- Self-join for manager comparisons (salary, department)
- Multi-condition filtering: dept, grade, hiredate

### Program 11 — Advanced Queries
- `DELETE` with `JOIN` on department location
- Top-5 earners using `ORDER BY ... LIMIT`
- Average of MAX and MIN salary using subqueries
- `HAVING COUNT(*) >= 3` for department size filtering
- Correlated subquery: manager salary vs. average of their own team

### Program 12 — Final Advanced Set
- Employees earning less than manager but more than any other manager (`ANY`)
- `COUNT(*)` of employees earning more than their manager
- Managers not reporting to PRESIDENT (chained self-join)
- `DELETE` using `NOT IN` subquery (orphan cleanup)
- Salary out of `salgrade` range using `NOT BETWEEN`
- Net pay (`sal + IFNULL(comm,0)`) compared against `ANY` salary
- Department name length matching employee count per department

---

## 🛠️ Tech Stack

- **Database:** MySQL 8.x
- **Schema:** Classic EMP/DEPT/SALGRADE (Oracle-style adapted for MySQL)

---

## 🚀 Getting Started

```sql
-- Step 1: Create & select database
CREATE DATABASE company_db;
USE company_db;

-- Step 2: Run program1.md to set up tables and seed data
-- Step 3: Run program8.md to add the salgrade table (required for programs 8–12)
-- Step 4: Run programs 2–12 progressively
```

---

## 💡 Key Concepts Covered

| Category | Concepts |
|----------|----------|
| **DDL** | `CREATE`, `ALTER`, `DROP` |
| **DML** | `INSERT`, `UPDATE`, `DELETE` (with JOIN & subquery) |
| **DQL** | `SELECT`, `WHERE`, `ORDER BY`, `GROUP BY`, `HAVING`, `LIMIT` |
| **Operators** | `BETWEEN`, `IN`, `NOT IN`, `LIKE`, `IS NULL`, `ANY`, `ALL` |
| **Aggregate** | `COUNT`, `SUM`, `MAX`, `MIN`, `AVG` |
| **String** | `UPPER`, `LOWER`, `CONCAT`, `LEFT`, `SUBSTRING`, `LENGTH` |
| **Date/Time** | `DATEDIFF`, `TIMESTAMPDIFF`, `DATE_FORMAT`, `DATE_ADD`, `DATE_SUB`, `CURDATE`, `LAST_DAY` |
| **Joins** | `INNER JOIN`, `LEFT JOIN`, `SELF JOIN`, multi-table |
| **Subqueries** | Scalar, Correlated, `IN`/`NOT IN`, `ANY`/`ALL`, `HAVING` |
| **Conditional** | `CASE`, `IFNULL`, Pivot via `SUM(CASE WHEN ...)` |

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).
