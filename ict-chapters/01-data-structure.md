# Chapter 01: Data Structure

> **Exam Style:** 15 high-priority questions with simple, clear, and exam-ready answers for Bangladesh Bank AD (ICT) Written Exam.

---

## A. Fundamental Concepts

### Q1. What is a Data Structure? Differentiate Linear vs Non-Linear and Static vs Dynamic Data Structures.
**Definition:**  
A **Data Structure** is a specific way of organizing, storing, and managing data in computer memory so it can be accessed and modified efficiently.

**1. Linear vs Non-Linear Data Structures:**

| Feature | Linear Data Structure | Non-Linear Data Structure |
|---|---|---|
| **Arrangement** | Elements are stored in a **sequential order** (one after another) | Elements are arranged **hierarchically or as networks** (not sequential) |
| **Traversal** | Can be traversed in a single run | Requires multi-level traversal (BFS/DFS/Inorder) |
| **Examples** | Array, Linked List, Stack, Queue | Tree, Binary Search Tree, Heap, Graph |

**2. Static vs Dynamic Data Structures:**
- **Static Data Structure:** Memory size is **fixed** at compile time (e.g., **Array**). Fast access, but wastes memory if unused or overflows if full.
- **Dynamic Data Structure:** Memory size **grows or shrinks** at runtime as needed (e.g., **Linked List, Tree, Graph**). Saves memory, uses pointers.

---

### Q2. What is an Abstract Data Type (ADT)? List common operations on data structures.
**Abstract Data Type (ADT):**  
An **ADT** defines a data type purely by **what operations it supports** and what rules it follows—*without* specifying how it is coded or stored internally in memory. *(Example: A `Stack ADT` defines `push()`, `pop()`, and `peek()`, whether implemented inside using an Array or a Linked List.)*

**Common Operations:**
1. **Traversing:** Visiting every element once (e.g., printing all items).
2. **Searching:** Finding the location of a given item.
3. **Insertion:** Adding a new element.
4. **Deletion:** Removing an existing element.
5. **Sorting:** Arranging elements in ascending or descending order.
6. **Merging:** Combining two sorted structures into one.

---

## B. Arrays and Linked Lists

### Q3. What is an Array? Explain 1D/2D arrays, Row-Major vs Column-Major order, and pros/cons.
An **Array** is a collection of elements of the **same data type** stored in **contiguous (side-by-side) memory locations**, accessed directly by an index (`arr[0]`).

- **1D Array:** A single list (`int marks[5]`).
- **2D Array:** A table of rows and columns (`int matrix[3][4]`).
  - **Row-Major Order:** Stores elements row by row (`Row 0`, then `Row 1`...) — used by C, C++, Python.
  - **Column-Major Order:** Stores elements column by column (`Col 0`, then `Col 1`...) — used by Fortran, MATLAB.

**Time Complexities:** Access by index: **$O(1)$** | Search (unsorted): **$O(n)$** | Insert/Delete (middle): **$O(n)$** (requires shifting elements).  
**Pros:** Ultra-fast $O(1)$ random access, cache-friendly.  
**Cons:** Fixed size, costly insertion/deletion in the middle.

---

### Q4. What is a Linked List? Explain its types and compare Arrays vs Linked Lists.
A **Linked List** is a linear collection of **Nodes** where each node holds **data** and a **pointer (link)** to the next node in memory (nodes do not sit side-by-side).

**Types:**
1. **Singly Linked List:** Each node points **forward** (`data | next`) until `NULL`.
2. **Doubly Linked List:** Each node has **two pointers** (`prev | data | next`), allowing forward and backward movement.
3. **Circular Linked List:** The last node points **back to the first node** instead of `NULL` (useful in round-robin CPU scheduling).

**Array vs Linked List:**

| Feature | Array | Linked List |
|---|---|---|
| **Memory Layout** | Contiguous (side-by-side) | Non-contiguous (scattered, linked via pointers) |
| **Size** | Fixed at creation | Dynamic (grows/shrinks freely) |
| **Access Speed** | **$O(1)$** direct index access | **$O(n)$** sequential traversal |
| **Insert / Delete (at head)** | $O(n)$ (shifting needed) | **$O(1)$** (just update pointers) |
| **Extra Memory** | None | Extra RAM needed for pointers |

---

## C. Stacks and Queues

### Q5. What is a Stack? Explain its operations and applications.
A **Stack** is a linear data structure that follows the **LIFO (Last-In, First-Out)** rule—the last element added is the first one removed (like a stack of plates).

**Basic Operations (all $O(1)$):**
- **`push(x)`:** Adds `x` to the top. *(If full → **Stack Overflow**.)*
- **`pop()`:** Removes and returns the top item. *(If empty → **Stack Underflow**.)*
- **`peek()` / `top()`:** Views the top item without removing it.

**Applications:**
1. **Function Call Stack & Recursion:** Stores return addresses and local variables.
2. **Undo / Redo:** Tracks edits in text editors and browsers (Back button history).
3. **Expression Conversion & Evaluation:** Converts Infix to Postfix and checks balanced parentheses `{[()]}`.

---

### Q6. Convert `(A + B) * C - D` from Infix to Postfix using a Stack, and explain Postfix evaluation.
**Infix to Postfix Conversion (`(A + B) * C - D`):**

| Symbol Read | Stack | Postfix Output |
|---|---|---|
| `(` | `(` | `` |
| `A` | `(` | `A` |
| `+` | `( +` | `A` |
| `B` | `( +` | `A B` |
| `)` | *(empty)* | `A B +` |
| `*` | `*` | `A B +` |
| `C` | `*` | `A B + C` |
| `-` | `-` *(pop `*` first)* | `A B + C *` |
| `D` | `-` | `A B + C * D` |
| End | *(empty)* | **`A B + C * D -`** |

**Postfix Evaluation (Using a Stack):**  
Scan left to right: push numbers onto the stack; whenever an operator (`+`, `-`, `*`, `/`) appears, pop the top two numbers (`op2` then `op1`), compute `op1 operator op2`, and push the result back.  
*(Example with `A=2, B=3, C=4, D=5`: `2 3 +` → `5`; `5 4 *` → `20`; `20 5 -` → **`15`**.)*

---

### Q7. What is a Queue? Explain Circular Queue, Priority Queue, and Deque with applications.
A **Queue** is a linear data structure following **FIFO (First-In, First-Out)**—the first item added (`enqueue` at Rear) is the first removed (`dequeue` from Front).

1. **Circular Queue:** Connects the last position back to the first (`(rear + 1) % size`) to reuse empty front slots wasted in a normal array queue.
2. **Priority Queue:** Every item has a priority; the **highest-priority** item is served first regardless of arrival time (e.g., emergency/VIP transactions, OS CPU scheduling).
3. **Deque (Double-Ended Queue):** Allows inserting and removing items from **both front and rear ends**.

**Applications:** Bank customer service token queues, CPU task scheduling, printer spooling, and BFS graph traversal.

---

## D. Trees and Heaps

### Q8. Explain Tree terminology and differentiate Binary Tree vs Binary Search Tree (BST).
A **Tree** is a non-linear hierarchical structure of connected nodes with no cycles:
- **Root:** Topmost node (no parent).
- **Leaf:** Node with zero children.
- **Degree:** Number of children a node has.
- **Depth:** Distance (edges) from the Root down to a node.
- **Height:** Longest path from a node down to a Leaf.

**Binary Tree vs Binary Search Tree (BST):**
- **Binary Tree:** Any tree where each node has **at most 2 children** (`left` and `right`), with no ordering rule.
- **BST:** A Binary Tree with a strict rule: for every node, **Left subtree values < Node value < Right subtree values**. *(Makes search, insert, delete average **$O(\log n)$**.)*

---

### Q9. Explain Tree Traversal algorithms with an example.
Consider this Binary Tree:
```text
      10
     /  \
    5    20
   / \
  3   7
```
1. **Inorder (Left → Root → Right):** `3, 5, 7, 10, 20` *(Notice: gives **sorted order** in a BST!)*
2. **Preorder (Root → Left → Right):** `10, 5, 3, 7, 20` *(Used to copy/serialize a tree.)*
3. **Postorder (Left → Right → Root):** `3, 7, 5, 20, 10` *(Used to delete a tree safely.)*
4. **Level-Order (BFS, level by level):** `10, 5, 20, 3, 7` *(Implemented using a Queue.)*

---

### Q10. What are AVL Trees and B+ Trees? Why are B/B+ Trees used in Database Indexing?
- **AVL Tree:** A self-balancing Binary Search Tree where the height difference (*balance factor*) between left and right subtrees of any node is at most `1` (`-1, 0, +1`), fixed using rotations—guaranteeing **$O(\log n)$** worst-case lookup.
- **B-Tree & B+ Tree:** Self-balancing **multi-way** search trees where each node holds many keys and children (not just 2). In a **B+ Tree**, all actual data pointers sit in the **leaf nodes**, and leaves are linked together sequentially.

**Why B+ Trees Are Used in Databases (PostgreSQL, MySQL):**
1. Very shallow tree height (millions of rows need only 3–4 disk reads).
2. Matches disk/SSD block sizes cleanly, reducing slow disk I/O.
3. Linked leaf nodes make **range queries** (`WHERE date BETWEEN ...`) super fast.

---

### Q11. What is a Heap? Explain Min-Heap, Max-Heap, and their uses.
A **Heap** is a **Complete Binary Tree** satisfying the heap order rule:
- **Max-Heap:** Every parent node is **greater than or equal to** its children (largest value sits at the root).
- **Min-Heap:** Every parent node is **smaller than or equal to** its children (smallest value sits at the root).

**Heapify & Uses:**  
`Heapify` restores the heap property in **$O(\log n)$** after inserting or deleting the root. Heaps are the best way to implement **Priority Queues** ($O(\log n)$ insert/extract) and **Heap Sort** ($O(n \log n)$ in-place sorting).

---

## E. Graphs and Hashing

### Q12. What is a Graph? Explain types and compare Adjacency Matrix vs Adjacency List.
A **Graph** $G = (V, E)$ consists of **Vertices (nodes)** connected by **Edges (links)**:
- **Directed vs Undirected:** Edges have one-way arrows (e.g., bank transfer `A → B`) vs two-way links (e.g., Facebook friends).
- **Weighted vs Unweighted:** Edges carry a numeric cost/distance (e.g., road km or transfer fee) vs equal weight.

**Graph Representation:**

| Feature | Adjacency Matrix ($V \times V$ 2D Array) | Adjacency List (Array of Linked Lists) |
|---|---|---|
| **Space Used** | **$O(V^2)$** (wastes RAM for sparse graphs) | **$O(V + E)$** (very memory efficient) |
| **Check if Edge Exists** | **$O(1)$** instant lookup | $O(\text{degree})$ |
| **Best For** | Dense graphs (many edges) | Sparse graphs (road maps, social/transaction networks) |

---

### Q13. Explain BFS and DFS Graph Traversal algorithms with differences and applications.

| Feature | BFS (Breadth-First Search) | DFS (Depth-First Search) |
|---|---|---|
| **Strategy** | Explores **level by level** (nearest neighbors first) | Explores **as deep as possible** before backtracking |
| **Data Structure** | **Queue (FIFO)** | **Stack (LIFO)** or Recursion |
| **Time Complexity** | $O(V + E)$ | $O(V + E)$ |
| **Applications** | Shortest path in unweighted graphs, GPS navigation, peer discovery | Cycle detection, topological sorting, solving mazes, **AML money-trail tracing** |

---

### Q14. What is Hashing? Explain Hash Functions, Collisions, and Collision Resolution.
**Hashing** converts a key (e.g., `Account_No`) into an array index using a **Hash Function** (`index = h(key) % table_size`), enabling average **$O(1)$** ultra-fast lookup in a **Hash Table**.

- **Collision:** Occurs when two different keys map to the exact same index (`h(k1) == h(k2)`).

**Collision Resolution Techniques:**
1. **Separate Chaining:** Each bucket in the table holds a **Linked List** of all items that hashed to that index. *(Simple, never fills up completely.)*
2. **Open Addressing:** Finds another empty slot inside the table itself using probing:
   - *Linear Probing:* Checks `index + 1, +2, +3...`
   - *Quadratic Probing:* Checks `index + 1², +2², +3²...`
   - *Double Hashing:* Uses a second hash function to jump cleanly.

---

## F. Practical Application

### Q15. Explain how Data Structures power a modern Bank's IT systems.
1. **B+ Trees (Core Banking Database):** Power SQL indexes in PostgreSQL/Oracle so searching 50 million accounts by `Account_No` or `Date` takes milliseconds.
2. **Hash Tables (Session & Cache Management):** Power Redis/in-memory caches to verify active mobile banking sessions, OTPs, and PIN attempts in **$O(1)$** time.
3. **Queues & Priority Queues (ATMs, Payment Switches & Branch Tokens):** Manage branch serials (FIFO), handle high-priority RTGS transfers ahead of routine batch jobs, and buffer burst transactions in Apache Kafka.
4. **Graphs (Anti-Money Laundering & Fraud Detection):** Model customers, accounts, and transfers as Graph nodes and edges; **BFS/DFS** detect circular money-laundering rings and shared scammer devices instantly.
5. **Stacks (Transaction Undo / Expression & Protocol Parsing):** Track nested function calls, validate JSON/XML payment payloads, and roll back failed step sequences safely.
