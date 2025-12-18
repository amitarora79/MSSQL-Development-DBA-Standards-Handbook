# MSSQL Development & DBA Standards Handbook

## Table of Contents
1. [The SQL "Top 5" Golden Rules](#the-sql-top-5-golden-rules)
2. [Naming Conventions](#1-naming-conventions)
3. [T-SQL Coding Standards](#2-t-sql-coding-standards)
4. [Index Optimization](#3-index-optimization)
5. [Stored Procedures & Functions](#4-stored-procedures--functions)
6. [Performance Tuning & Execution Plans](#5-performance-tuning)
7. [Security: Preventing SQL Injection](#7-security-preventing-sql-injection)
8. [Transaction Management](#8-transaction-management)
9. [Database Design & Normalization](#9-database-design)
10. [Master Code Review Checklist](#10-master-code-review-checklist)

---

## ⚡ The SQL "Top 5" Golden Rules
1. **SARGability:** Never use functions on indexed columns in `WHERE` clauses (e.g., use `Col >= '2025-01-01'` instead of `YEAR(Col) = 2025`).
2. **No `SELECT *`:** Explicitly name columns to reduce IO overhead, leverage covering indexes, and prevent breaking code during schema changes.
3. **Set-Based Logic:** Avoid `CURSORS` and `WHILE` loops. SQL is optimized for set operations; RBAR (Row By Agonizing Row) is a performance killer.
4. **Transaction Control:** Use `TRY...CATCH` with `SET XACT_ABORT ON` for reliable error handling.
5. **Data Type Matching:** Always match data types in `JOIN` and `WHERE` clauses to prevent "Implicit Conversions."

---

## 1. Naming Conventions
| Object | Convention | Example |
| :--- | :--- | :--- |
| **Tables** | PascalCase (Plural) | `Customers`, `OrderItems` |
| **Stored Procs** | PascalCase (Prefix `usp_`) | `usp_GetOrderDetails` |
| **Views** | PascalCase (Prefix `vw_`) | `vw_ActiveSubscriptions` |
| **Primary Keys** | `Id` or `TableNameId` | `CustomerId` |
| **Foreign Keys** | `FK_SourceTable_TargetTable` | `FK_Orders_Customers` |
| **Indexes** | `IX_Table_Columns` | `IX_Users_Email` |

> **Note:** Never use the `sp_` prefix for user-defined stored procedures. SQL Server checks the `master` database first for `sp_` procs, resulting in a performance hit.

---

## 2. T-SQL Coding Standards
* **Formatting:** Use uppercase for keywords (`SELECT`, `FROM`, `JOIN`) and terminate all statements with a semicolon `;`.
* **Aliases:** Use the `AS` keyword for clarity. Always use table aliases in joins (e.g., `FROM Orders AS o`).
* **Schema:** Always use the schema prefix (e.g., `FROM dbo.Users`) to help the optimizer bypass schema resolution.

---

## 3. Index Optimization

* **Clustered Index:** One per table. Choose a unique, narrow, and ever-increasing column (usually an `IDENTITY` column).
* **Covering Indexes:** Use the `INCLUDE` clause in non-clustered indexes to satisfy the entire query from the index tree without "Bookmark Lookups."
* **Avoid Over-Indexing:** Every index slows down `INSERT`, `UPDATE`, and `DELETE`. Monitor index usage and remove unused ones.

---

## 4. Stored Procedures & Functions

### 4.1 General Standards
* **SET NOCOUNT ON:** Always include this at the top to suppress "X rows affected" messages. This saves network bandwidth and prevents interference with some ORMs/Mappers.
* **Logic Isolation:** Use Stored Procedures for data modification; use **Inline Table-Valued Functions (iTVFs)** for reusable read logic.

### 4.2 Parameter Management
* **Parameter Sniffing:** If a procedure performs inconsistently based on inputs, use `OPTIMIZE FOR UNKNOWN` or local variable masking.
* **Default Values:** Provide sensible defaults for optional parameters to prevent runtime execution failures.

### 4.3 The Function Performance Trap

* **Avoid Scalar UDFs in SELECT:** They act like hidden cursors, executing once per row. This prevents the optimizer from parallelizing the query.
* **Prefer Inline TVFs:** Inline functions are treated like Views and are "expanded" into the main execution plan. Avoid **Multi-statement TVFs**, as they use internal table variables and have high overhead.

---

## 5. Performance Tuning

* **Execution Plans:** Aim for **Index Seeks** (efficient lookups) over **Index Scans** (reading the whole index).
* **Statistics:** Ensure `AUTO_UPDATE_STATISTICS` is enabled. Stale statistics lead to poor execution plans.
* **Implicit Conversion:** Avoid comparing different types (e.g., `VARCHAR` to `NVARCHAR`). This forces SQL to convert every row in a table to match the type, disabling index usage.

---

## 6. Security: Preventing SQL Injection
SQL Injection occurs when untrusted user input is concatenated into a SQL command.

### 6.1 Attack Types
* **Tautology:** Using `' OR 1=1 --` to bypass auth.
* **Union-Based:** Appending `UNION SELECT` to dump data from other tables.
* **Blind SQLi:** Using `WAITFOR DELAY` to infer data based on response time.

### 6.2 Mandatory Defenses
* **Always Parameterize:** Use `SqlParameter` in C# or parameters in `usp_`. 
* **Dynamic SQL:** Never use `EXEC(@sql)`. Always use `sp_executesql` with defined parameters.
  ```sql
  DECLARE @Sql NVARCHAR(MAX) = N'SELECT * FROM dbo.Users WHERE Email = @Email';
  EXEC sp_executesql @Sql, N'@Email NVARCHAR(255)', @Email = @UserInput;
  ```
  Principle of Least Privilege: Use a dedicated Login/User with only EXECUTE and SELECT permissions. Deny sys table access.

  ---

  ---

## 7. Security: Preventing SQL Injection
SQL Injection is a critical vulnerability where an attacker injects malicious T-SQL code into input fields to manipulate the database.



### 7.1 Attack Vectors
* **Tautology:** Using `' OR 1=1 --` to force a `TRUE` result, bypassing login screens.
* **Union-Based:** Appending `UNION SELECT` to extract data from unauthorized tables (e.g., dumping the `Credentials` table).
* **Blind/Time-based:** Using `WAITFOR DELAY '0:0:10'` to confirm the existence of data based on server response lag.

### 7.2 Defensive Coding Patterns (Mandatory)
1. **Always Parameterize:** Input must never be treated as executable code.
   * **C# Example:** Use `command.Parameters.Add("@val", SqlDbType.Int).Value = input;`.
2. **Sanitize Dynamic SQL:** Never use `EXEC(@sql)`. Always use `sp_executesql` which allows for parameter definition.
   ```sql
   -- CORRECT DYNAMIC SQL PATTERN
   DECLARE @Sql NVARCHAR(MAX) = N'SELECT * FROM dbo.Users WHERE Email = @Email';
   EXEC sp_executesql @Sql, N'@Email NVARCHAR(255)', @Email = @UserInput;
   ```
 
 Principle of Least Privilege: Ensure the application's Database User has only EXECUTE and SELECT permissions. It should never be a member of db_owner.

Input Validation: Use "Allow-lists" (e.g., ensuring a SortColumn parameter matches a known list of columns) rather than passing raw strings.

---

## 8. Transaction Management
Proper transaction handling prevents data corruption, ensures atomicity, and minimizes resource locking.



### 8.1 The "Gold Standard" Transaction Template
Always use `SET XACT_ABORT ON` to ensure that the transaction is automatically rolled back if the connection is lost or a statement fails.

```sql
CREATE PROCEDURE dbo.usp_ProcessOrder
    @OrderId INT
AS
BEGIN
    SET NOCOUNT ON;
    SET XACT_ABORT ON; -- Mandatory for transactional integrity

    BEGIN TRY
        BEGIN TRANSACTION;

        -- 1. Deduct Inventory
        -- 2. Update Order Status
        -- 3. Log Transaction

        COMMIT TRANSACTION;
    END TRY
    BEGIN CATCH
        -- Rollback if a transaction is still active
        IF @@TRANCOUNT > 0 ROLLBACK TRANSACTION;

        -- Re-throw the error to be caught by the C# Backend
        -- THROW returns the original error message, state, and severity
        THROW; 
    END CATCH
END;
```
8.2 Best Practices
Keep transactions as short as possible: Long-running transactions hold locks, causing blocking and deadlocks in high-concurrency environments.

Avoid Nested Transactions: SQL Server does not support true nested transactions; a ROLLBACK in an inner block will roll back the entire transaction stack.

Isolation Levels: Understand READ COMMITTED SNAPSHOT (RCSI). It allows readers not to block writers and vice versa, significantly improving application throughput.

---

## 9. Database Design & Normalization
A well-structured schema is the foundation of a performant and scalable system. Proper design prevents data anomalies and simplifies complex queries.



### 9.1 The Normalization Standard
Aim for **3rd Normal Form (3NF)** as the default for transactional (OLTP) databases.
* **1NF:** Eliminate duplicate columns and ensure every field contains a single (atomic) value.
* **2NF:** Ensure all non-key columns depend on the entire Primary Key.
* **3NF:** Ensure no non-key column depends on another non-key column (No transitive dependencies).

### 9.2 Data Integrity Rules
* **Primary Keys:** Every table must have a Primary Key. Use `IDENTITY` columns or `SEQUENCES` for surrogate keys.
* **Foreign Keys:** Enforce relationships at the database level. Never rely on the application to maintain referential integrity.
* **Check Constraints:** Use constraints to restrict data ranges (e.g., `CONSTRAINT CK_Price CHECK (Price > 0)`).
* **Unique Constraints:** Use for "Alternate Keys" like Email addresses or Social Security numbers to prevent duplicates.

### 9.3 Advanced Storage & Selection
* **Soft Deletes:** Use an `IsDeleted` (bit) or `DeletedAt` (datetimeoffset) column. Avoid physical `DELETE` operations to maintain an audit trail.
* **Data Types Matter:** * Use `DATETIME2` or `DATETIMEOFFSET` instead of `DATETIME`.
    * Use `NVARCHAR(4000)` or less if possible; `NVARCHAR(MAX)` is stored out-of-row and can slow down data retrieval.
    * Use `DECIMAL(18,2)` for currency; never use `FLOAT` or `REAL` for financial data due to rounding errors.

### 9.4 Physical Design

* **Clustered Index:** Choose a column that is unique, narrow, and ever-increasing (like an ID) to minimize page splits.
* **Sparse Columns:** Use for columns that have a high percentage of NULL values to save disk space.
* **Compression:** Consider `ROW` or `PAGE` compression for very large historical tables to reduce IO

---

## 10. Master Code Review Checklist
This checklist ensures that every script, stored procedure, and schema change adheres to the performance, security, and maintainability standards defined in this handbook.

### A. Security & Injection Prevention
- [ ] **No Concatenation:** Is there any string concatenation used to build queries? (Must use parameters).
- [ ] **Dynamic SQL:** If dynamic SQL is used, is it executed via `sp_executesql` with typed parameters?
- [ ] **Permissions:** Does the script require `sysadmin` or `db_owner` rights? (It should run with the least privilege possible).
- [ ] **Error Leaks:** Are database-specific errors (like syntax or table names) caught and prevented from being sent to the UI?

### B. Performance & SARGability
- [ ] **Select List:** Is `SELECT *` avoided? (Specific columns must be named).
- [ ] **Search Arguments (SARG):** Are there functions on columns in the `WHERE` or `JOIN` clauses (e.g., `WHERE LEFT(Name, 3) = 'ABC'`)? (These must be rewritten to allow index usage).
- [ ] **Functions:** Are Scalar UDFs used in the `SELECT` list of a large query? (Replace with Inline TVFs or Joins).
- [ ] **Joins:** Do all joined columns have matching data types to avoid implicit conversion scans?
- [ ] **Loops:** Are `CURSORS` or `WHILE` loops used where a set-based `UPDATE` or `INSERT` would work?

### C. Indexing & Schema
- [ ] **Clustered Index:** Does the new table have a primary key/clustered index?
- [ ] **Non-Clustered:** Are there indexes for the columns used in `WHERE`, `JOIN`, and `ORDER BY` clauses?
- [ ] **Redundancy:** Does this new index duplicate an existing one (e.g., a prefix of an existing composite index)?
- [ ] **Data Types:** Are you using the smallest sufficient data type (e.g., `TINYINT` vs `INT`)?

### D. Transactions & Logic
- [ ] **XACT_ABORT:** Is `SET XACT_ABORT ON` present at the top of the procedure?
- [ ] **Try/Catch:** Are all DML operations (`INSERT/UPDATE/DELETE`) wrapped in a `TRY...CATCH` block?
- [ ] **Transaction Scope:** Is the transaction kept as short as possible?
- [ ] **NoCount:** Is `SET NOCOUNT ON` included to reduce network traffic and prevent ADO.NET overhead?

### E. Standards & Maintainability
- [ ] **Naming:** Does the object follow the naming convention (`usp_`, `vw_`, `IX_`, etc.)?
- [ ] **Schema Prefix:** Are all objects referenced with their schema (e.g., `dbo.TableName`)?
- [ ] **Formatting:** Are SQL keywords (`SELECT`, `FROM`, `BEGIN`, `COMMIT`) in ALL CAPS?
- [ ] **Semicolons:** Does every statement end with a semicolon `;`?
- [ ] **Comments:** Is there a header explaining the purpose, author, and version history?



---
