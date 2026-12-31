# Chapter 05: Database Management Systems (DBMS)

> **Exam Style:** Simple, clear, and easy-to-remember points for Bangladesh Bank AD (ICT) Written Exam.

---

## A. Database Fundamentals

### Q1. What is a DBMS? Explain its functions, pros/cons, and compare with File Processing System.
**Definition:**  
A **DBMS (Database Management System)** is software (like PostgreSQL, MySQL, Oracle) used to create, store, update, secure, and retrieve structured data efficiently.

**Major Functions:** Data definition, storage management, query processing (SQL), transaction/concurrency control, security/access control, and backup & recovery.  
**Advantages:** Reduces data duplication, ensures consistency, shares data safely among many users, strong security.  
**Disadvantages:** Higher software/hardware cost, complexity, needs skilled DBAs.

**File Processing System vs DBMS:**
- *File System:* Stores data in separate isolated files; high duplication, inconsistent data, poor security, hard to query.
- *DBMS:* Centralized control, minimal redundancy, strong ACID consistency, multi-user access, and SQL querying.

---

### Q2. Explain the Three-Schema Architecture of DBMS and Data Independence.
1. **External Level (View Level):** Shows only the specific data each user needs (e.g., a teller sees customer balance, not HR payroll).
2. **Conceptual Level (Logical Level):** Describes *what* data is stored in the whole database and the relationships between tables.
3. **Internal Level (Physical Level):** Describes *how* data is physically stored on disk (indexes, blocks, compression).

**Data Independence** means changing one level does not break the level above it:
- **Logical Data Independence:** Changing the Conceptual schema (e.g., adding a new column to a table) without changing user Views or app code.
- **Physical Data Independence:** Changing physical storage (e.g., moving from HDD to SSD or adding an index) without changing the Conceptual tables.

---

### Q3. What is an ER Model? Explain its concepts and draw an ER diagram for a Banking System.
An **ER (Entity-Relationship) Model** visually maps real-world objects and their relationships before creating database tables:
- **Entity:** A real-world object (e.g., `Customer`, `Account`, `Branch`) — drawn as a **Rectangle**.
- **Attribute:** Property of an entity (e.g., `Customer_ID`, `Name`, `Balance`) — drawn as an **Oval**.
- **Relationship:** How entities connect (e.g., `Owns`, `Maintains`) — drawn as a **Diamond**.
- **Cardinality:** Number of links (`1:1`, `1:N`, `M:N` — e.g., one Customer can have many Accounts `1:N`).
- **Participation Constraints:** *Total* (every Account must belong to a Customer — double line) vs *Partial* (single line).

**Banking ER Diagram (Simple Text Diagram):**
```text
(Cust_ID) (Name) (Phone)                  (Acc_No) (Type) (Balance)
     \      |      /                             \    |    /
   [ CUSTOMER ] ──1── < OWNS > ──N── [ ACCOUNT ] ──N── < HELD_AT > ──1── [ BRANCH ]
                                         │                                 /      \
                                         N                         (Branch_ID)  (Location)
                                    < PERFORMS >
                                         │
                                         M
                                  [ TRANSACTION ] ── (Txn_ID, Amount, Date)
```

---

### Q4. What is RDBMS? Explain database keys with examples.
An **RDBMS (Relational DBMS)** stores data in 2D tables (relations) linked by common columns.

1. **Super Key:** Any set of one or more columns that uniquely identifies a row (e.g., `{Account_No}` or `{Account_No, Name}`).
2. **Candidate Key:** A **minimal** Super Key with no extra unnecessary columns (e.g., `Account_No` or `NID`).
3. **Primary Key (PK):** The chosen Candidate Key used as the main unique ID of a table (`NOT NULL`, `UNIQUE`, e.g., `Customer_ID`).
4. **Foreign Key (FK):** A column in one table that points to the Primary Key of another table to link them (e.g., `Customer_ID` inside the `Accounts` table).
5. **Composite Key:** A Primary Key made of two or more columns combined (e.g., `{Order_ID, Product_ID}`).

---

## B. Database Design and Normalization

### Q5. What is Normalization? Explain 1NF, 2NF, 3NF, and BCNF with examples.
**Normalization** is the step-by-step process of organizing tables to eliminate duplicate data and prevent Insert, Update, and Delete anomalies.

1. **1NF (First Normal Form):** Every cell must hold **atomic (single) values**, no repeating groups.  
   *Example:* Split `Phones = "01711, 01811"` into separate rows so each row has one phone number.
2. **2NF (Second Normal Form):** Must be in **1NF** + **no Partial Dependency** (every non-key column must depend on the *entire* composite primary key, not just half of it).  
   *Example:* In `{Student_ID, Course_ID} -> Student_Name`, `Student_Name` depends only on `Student_ID`, so move `Student_Name` to a `Students` table.
3. **3NF (Third Normal Form):** Must be in **2NF** + **no Transitive Dependency** (non-key columns must depend *only* on the Primary Key, not on another non-key column).  
   *Example:* In `Employee(Emp_ID, Dept_ID, Dept_Name)`, `Dept_Name` depends on `Dept_ID` (non-key), so move `Dept_Name` to a `Departments` table.
4. **BCNF (Boyce-Codd Normal Form):** A stricter 3NF where for every functional dependency `X -> Y`, `X` **must be a Super Key**.

---

### Q6. What are Functional Dependencies? Explain Full, Partial, and Transitive Dependencies.
A **Functional Dependency (`X -> Y`)** means the value of attribute `X` uniquely determines the value of attribute `Y` (e.g., `Account_No -> Balance`).
- **Full FD:** `Y` depends on the *entire* composite key `{A, B}`, not on `A` or `B` alone.
- **Partial FD:** `Y` depends on *part* of a composite key (removed in **2NF**).
- **Transitive FD:** `A -> B` and `B -> C`, so `A -> C` indirectly (removed in **3NF**).

---

### Q7. What is a Database Transaction? Explain ACID properties with banking examples.
A **Transaction** is a single logical unit of work (made of one or more SQL operations) that must either finish completely or fail completely.

**ACID Properties (Example: Transferring Tk 5,000 from Account A to B):**
1. **Atomicity ("All or Nothing"):** Both debit from A and credit to B must succeed together; if credit fails, debit is rolled back automatically.
2. **Consistency:** Total money across A and B before and after the transfer remains valid and obeys all rules (e.g., no negative balance).
3. **Isolation:** Two concurrent transfers on Account A cannot interfere with each other and corrupt the balance.
4. **Durability:** Once committed, the updated balances stay saved permanently on disk even if power crashes 1 second later.

---

## C. SQL and Database Operations

### Q8. Explain SQL command categories and differentiate DELETE, DROP, and TRUNCATE.
1. **DDL (Data Definition):** Defines table structures — `CREATE`, `ALTER`, `DROP`, `TRUNCATE`.
2. **DML (Data Manipulation):** Changes table data — `INSERT`, `UPDATE`, `DELETE`.
3. **DQL (Data Query):** Reads data — `SELECT`.
4. **DCL (Data Control):** Manages permissions — `GRANT`, `REVOKE`.
5. **TCL (Transaction Control):** Controls transactions — `COMMIT`, `ROLLBACK`, `SAVEPOINT`.

**DELETE vs TRUNCATE vs DROP:**

| Feature | DELETE | TRUNCATE | DROP |
|---|---|---|---|
| **Type** | DML | DDL | DDL |
| **What It Removes** | Specific rows (with `WHERE`) or all rows | **All rows** instantly (keeps table structure) | **Entire table** (data + structure) |
| **Can Rollback?** | Yes | Usually No (resets identity/auto-increment) | No |

---

### Q9. Explain SQL Joins with examples.
Suppose `Customers (ID, Name)` and `Accounts (AccNo, CustID)`:
1. **INNER JOIN:** Returns only rows that match in **both** tables.  
   `SELECT Name, AccNo FROM Customers INNER JOIN Accounts ON Customers.ID = Accounts.CustID;`
2. **LEFT JOIN:** Returns **all rows from the left table** (`Customers`) + matching rows from right (or `NULL` if no account).
3. **RIGHT JOIN:** Returns **all rows from the right table** (`Accounts`) + matching rows from left.
4. **FULL OUTER JOIN:** Returns all rows when there is a match in either left or right table.
5. **CROSS JOIN:** Returns the Cartesian product (every row of Table A paired with every row of Table B).

---

### Q10. Explain SQL Views, Indexes, and Stored Procedures.
1. **Views:** Saved virtual tables created by a `SELECT` query. *Pros:* Hides sensitive columns and simplifies complex joins. *Cons:* Complex views can be slow.
2. **Indexes:** Special lookup structures (like a book's index, usually B-Tree) that make `SELECT` searches super fast. *Cons:* Uses extra disk space and slows down `INSERT/UPDATE` slightly.
3. **Stored Procedures:** Precompiled SQL code saved inside the database and called by name. *Pros:* Fast execution, reusable business rules, prevents SQL injection. *Cons:* Harder to version-control than app code.

---

### Q11. What is a Database Trigger? Explain BEFORE and AFTER triggers with uses.
A **Trigger** is SQL code that runs **automatically** whenever an `INSERT`, `UPDATE`, or `DELETE` happens on a table.
- **BEFORE Trigger:** Runs *before* the change is saved (used to validate inputs, block invalid withdrawals, or auto-fill timestamps).
- **AFTER Trigger:** Runs *after* the change is saved (used to write an **audit log** recording who changed a customer's balance and when).

---

## D. Advanced Database Concepts

### Q12. What is Concurrency Control? Explain protocols and concurrency problems.
**Concurrency Control** manages simultaneous transactions so they don't corrupt data:
- **Lost Update:** Two users update the same account balance at once, and one update overwrites the other.
- **Dirty Read:** Transaction B reads uncommitted temporary data from Transaction A, which later rolls back.

**Protocols:**
1. **Lock-Based Protocols:** Shared locks (for reading) and Exclusive locks (for writing).
2. **Two-Phase Locking (2PL):** Every transaction has a *Growing Phase* (acquires all locks, releases none) followed by a *Shrinking Phase* (releases locks, acquires none)—guarantees serializability.
3. **Timestamp Ordering:** Orders transactions strictly by start timestamp so older transactions go first.
4. **Optimistic Concurrency Control:** Lets transactions run without locks and checks for conflicts only at `COMMIT` time (great when conflicts are rare).

---

### Q13. Explain Database Recovery techniques.
When a database crashes mid-transaction, recovery restores it to a consistent state:
1. **Log-Based Recovery:** Every change writes an entry (`Undo` old value, `Redo` new value) to a **Write-Ahead Log (WAL)** before updating the main disk. After a crash, committed transactions are **Redone** and incomplete ones are **Undone**.
2. **Checkpointing:** Periodically flushes all RAM changes to disk and marks a safe checkpoint in the log so crash recovery doesn't need to scan logs from the very beginning.
3. **Shadow Paging:** Keeps two page tables (Current and Shadow); updates write to new pages and switch pointers atomically at commit (no undo/redo logs needed, though causes fragmentation).

---

## E. Practical and Analytical Questions

### Q14. Explain Distributed DBMS, replication, fragmentation, and compare with Centralized DB.
A **Distributed DBMS** stores data across multiple physically separate computers connected by a network, appearing to users as one database.
- **Fragmentation:** Splitting a table into parts—*Horizontal* (rows by branch/city) or *Vertical* (columns)—stored closer to users.
- **Replication:** Keeping copies of data on multiple servers for faster reading and fault tolerance.

**Centralized vs Distributed:** Centralized is simpler, cheaper, and easier to keep consistent; Distributed offers higher availability, faster local branch access, and easy scaling, though harder to sync and secure.

---

### Q15. Design a centralized database system for a commercial bank (accounts, deposits, withdrawals, transfers).
1. **ER Diagram:** Core entities: `Customer (1:N) Account`, `Branch (1:N) Account`, `Account (1:N) Transaction`.
2. **Table Structure & Keys (Normalized to 3NF):**
   - `branches(branch_id PK, name, city)`
   - `customers(customer_id PK, full_name, nid UNIQUE, phone)`
   - `accounts(account_id PK, customer_id FK, branch_id FK, balance_minor, status)`
   - `transactions(txn_id PK, from_acc FK, to_acc FK, type, amount_minor, created_at)`
3. **SQL Queries (Deposit & Withdrawal):**
   - *Deposit:*
     ```sql
     BEGIN;
     UPDATE accounts SET balance_minor = balance_minor + 500000 WHERE account_id = 101;
     INSERT INTO transactions(to_acc, type, amount_minor) VALUES (101, 'DEPOSIT', 500000);
     COMMIT;
     ```
   - *Withdrawal (checking enough funds):*
     ```sql
     BEGIN;
     UPDATE accounts SET balance_minor = balance_minor - 200000
     WHERE account_id = 101 AND balance_minor >= 200000;
     INSERT INTO transactions(from_acc, type, amount_minor) VALUES (101, 'WITHDRAW', 200000);
     COMMIT;
     ```
4. **ACID in Fund Transfers:** Debit + credit + ledger insert run inside a single `BEGIN ... COMMIT` block so partial failure rolls back cleanly.
5. **Concurrency & Locking:** Use `SELECT ... FOR UPDATE` row locks (or 2PL) during transfers so two simultaneous withdrawals cannot overdraw an account.
6. **Backup, Recovery & Security:** Enable Write-Ahead Logging (WAL) with synchronous DR replication, daily encrypted backups, TLS connections, AES-256 at rest, RBAC, and `AFTER` audit triggers.
