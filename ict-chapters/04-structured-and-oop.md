# Chapter 04: Structured and Object-Oriented Programming

> **Exam Style:** Simple, clear, and easy-to-remember points for Bangladesh Bank AD (ICT) Written Exam.

---

## A. Programming Fundamentals

### Q1. What is Structured Programming? Explain Sequence, Selection, and Iteration with examples.
**Structured Programming** is a programming approach that breaks a program into small, clear functions/blocks using three standard control structures—avoiding messy `goto` jumps.

1. **Sequence:** Statements run one after another in order from top to bottom.  
   `int a = 5; int b = 10; int sum = a + b;`
2. **Selection (Decision):** Runs code based on a true/false condition (`if-else`, `switch`).  
   `if (balance >= amount) { withdraw(); } else { printf("Low balance"); }`
3. **Iteration (Looping):** Repeats a block of code while a condition stays true (`for`, `while`, `do-while`).  
   `for (int i = 1; i <= 5; i++) { printf("%d\n", i); }`

---

### Q2. Differentiate Compiler, Interpreter, and Assembler. Explain stages of compilation.

| Translator | What It Does | Speed & Errors | Example |
|---|---|---|---|
| **Compiler** | Translates the **entire** high-level program into machine code before running | Runs very fast; shows all syntax errors after scanning whole file | C, C++, Go |
| **Interpreter** | Translates and runs **line by line** | Slower execution; stops immediately at the first error | Python, JavaScript |
| **Assembler** | Translates **Assembly language** into machine code (`0`s and `1`s) | Direct 1-to-1 hardware translation | NASM, MASM |

**Stages of Compilation:**
1. **Lexical Analysis:** Breaks source code into tokens (keywords, variable names, operators).
2. **Syntax Analysis (Parsing):** Checks grammar rules and builds a Syntax Tree.
3. **Semantic Analysis:** Checks meaning and data types (e.g., cannot add a string to an integer safely).
4. **Optimization:** Removes dead/slow code to make the program run faster and use less memory.
5. **Code Generation:** Produces the final machine code / executable file.

---

### Q3. Differentiate between Call by Value and Call by Reference with examples.

| Feature | Call by Value | Call by Reference |
|---|---|---|
| **How It Works** | Passes a **copy** of the variable's value | Passes the **memory address (pointer/reference)** of the original variable |
| **Original Changed?** | **No** (changes inside function do not affect original) | **Yes** (changes inside function modify the original variable) |
| **Safety & Memory** | Safer against accidental edits; uses extra memory for big copies | Faster for large structs/arrays; risk of accidental changes |

**C++ Example:**
```cpp
void byValue(int x) { x = 50; }      // caller's variable stays unchanged
void byRef(int &x)  { x = 50; }      // caller's variable becomes 50
```

---

### Q4. What is Recursion? Differentiate Direct vs Indirect Recursion and Recursion vs Iteration.
**Recursion** is a technique where a function **calls itself** to solve smaller sub-problems until it reaches a **base case** (stopping condition).
- **Direct Recursion:** Function `A()` calls `A()` itself (`fact(n) = n * fact(n-1)`).
- **Indirect Recursion:** Function `A()` calls `B()`, and `B()` calls `A()`.

**Recursion vs Iteration:**
- *Recursion* uses function call stack (cleaner code for trees/divide-and-conquer, but uses more RAM and risks stack overflow).
- *Iteration* uses `for`/`while` loops (faster, uses constant memory, slightly harder for tree problems).

---

## B. Object-Oriented Programming (OOP)

### Q5. What is OOP? Explain its 4 pillars with examples.
**OOP (Object-Oriented Programming)** models software around real-world **Objects** that bundle data (attributes) and actions (methods) together.

1. **Encapsulation:** Wrapping data and methods inside a single class and hiding sensitive fields (`private balance`) behind controlled public methods (`deposit()`, `getBalance()`).
2. **Abstraction:** Showing only essential features while hiding complex internal details (e.g., pressing an ATM "Withdraw" button without seeing database/network code).
3. **Inheritance:** Allowing a child class (`SavingsAccount`) to reuse properties and methods of a parent class (`BankAccount`).
4. **Polymorphism:** "Many forms"—one interface or method name behaving differently depending on the object (e.g., `calculateInterest()` works differently for Savings vs Fixed Deposit accounts).

---

### Q6. Explain Class, Object, and Class vs Instance vs Local Variables.
- **Class:** A blueprint or template defining attributes and methods (e.g., `Account` blueprint).
- **Object:** A real usable instance created in memory from a class (e.g., Rahim's `acc1` and Karim's `acc2`).

**Variables Comparison:**
1. **Local Variable:** Declared inside a method/block; exists only while that method runs.
2. **Instance Variable:** Declared inside a class (non-`static`); each object gets its own separate copy (`acc1.balance`, `acc2.balance`).
3. **Class (Static) Variable:** Declared with `static`; **one shared copy** across all objects of that class (e.g., `bankInterestRate`).

---

### Q7. Explain the 5 types of Inheritance with diagrams and advantages.
```text
Single:       Multiple:       Multilevel:    Hierarchical:     Hybrid:
   A            A   B             A               A              A
   │             ╲ ╱              │              ╱ ╲            ╱ ╲
   B              C               B             B   C          B   C
                                  │                             ╲ ╱
                                  C                              D
```
1. **Single:** One child inherits from one parent (`A → B`).
2. **Multiple:** One child inherits from two+ parents (`A, B → C` — supported in C++, via Interfaces in Java).
3. **Multilevel:** Chain of inheritance (`A → B → C`).
4. **Hierarchical:** Multiple children inherit from one parent (`A → B` and `A → C`).
5. **Hybrid:** Combination of two or more types above.

**Advantages:** Code reusability, cleaner structure, easier maintenance, and supports polymorphism.

---

### Q8. Explain Polymorphism: Compile-Time vs Run-Time (Overloading vs Overriding).
- **Compile-Time Polymorphism (Method Overloading):** Multiple methods in the **same class** have the same name but **different parameters**. Resolved during compilation.  
  *Example:* `transfer(toAcc, amount)` and `transfer(toAcc, amount, note)`.
- **Run-Time Polymorphism (Method Overriding):** A **child class** rewrites a method already defined in its **parent class** (same name and parameters). Resolved at runtime.  
  *Example:* Parent `Account.interest()` overridden by `SavingsAccount.interest()` (`5%`) and `CurrentAccount.interest()` (`0%`).

---

### Q9. Differentiate Abstraction vs Encapsulation. How do Abstract Classes and Interfaces work?
- **Encapsulation** is *hiding internal data* (`private` fields + getters/setters) to protect it.
- **Abstraction** is *hiding implementation complexity* and showing only *what* an object can do.

**Implementing Abstraction:**
- **Abstract Class:** Can have both abstract methods (no body) and regular concrete methods, plus instance variables (extended with `extends`).
- **Interface:** A pure contract of abstract methods (no implementation details), allowing a class to implement multiple interfaces (`implements`).

---

### Q10. Explain Constructors and Destructors and constructor types.
- **Constructor:** A special method with the **same name as the class** (no return type) called **automatically when an object is created** to initialize values.
  - *Default Constructor:* Takes no arguments (`Account() { balance = 0; }`).
  - *Parameterized Constructor:* Takes starting arguments (`Account(double b) { balance = b; }`).
  - *Copy Constructor:* Creates a new object by copying an existing object.
- **Destructor:** Called **automatically when an object is destroyed** (`~Account()` in C++) to free memory, close files, or release DB connections.

---

## C. Programming Language Concepts

### Q11. Differentiate Procedural Programming (C) vs OOP (C++).

| Feature | Procedural (C) | Object-Oriented (C++) |
|---|---|---|
| **Paradigm** | Top-down; focuses on functions/steps | Bottom-up; focuses on objects & data |
| **Data Security** | Global data is open and less secure | High security via `private`/`protected` encapsulation |
| **Inheritance & Polymorphism** | Not supported | Fully supported |
| **Code Reusability** | Low (mostly copy/function reuse) | High (via classes, inheritance, templates) |

---

### Q12. What is Exception Handling? Explain `try`, `catch`, `finally`, and `throw`.
**Exception Handling** catches runtime errors gracefully (like dividing by zero or missing files) so the program does not crash unexpectedly:
- **`try`:** Wraps code that might fail.
- **`throw`:** Signals/raises a custom error (`throw InsufficientBalanceException()`).
- **`catch`:** Catches the error and handles it safely (e.g., shows a clear message).
- **`finally`:** Always runs whether an error happened or not (ideal for closing DB connections/files).

---

### Q13. What are Pointers in C? Differentiate Pointers vs References.
A **Pointer** is a variable that stores the **memory address** of another variable:
- *Declaration:* `int *p;`
- *Initialization:* `int x = 10; p = &x;` (`&` gets address)
- *Dereferencing:* `printf("%d", *p);` (`*` reads/edits value `10`)
- *Pointer Arithmetic:* `p++` moves the pointer forward by `sizeof(int)` bytes (useful for traversing arrays).

**Pointers vs References (C++):** A Pointer can be `NULL`, reassigned to another address, and supports arithmetic; a Reference (`int &r = x;`) is an alias that cannot be `NULL` and cannot be reassigned.

---

## D. Practical and Analytical Questions

### Q14. Write an OOP Bank Account Management System and explain how OOP principles apply.
```cpp
#include <iostream>
using namespace std;

class BankAccount {
private:                        // Encapsulation: balance hidden from direct edits
    string accNo, owner;
    double balance;
public:
    BankAccount(string a, string o, double b) : accNo(a), owner(o), balance(b) {}
    void deposit(double amt) {
        if (amt > 0) { balance += amt; cout << "Deposited: " << amt << endl; }
        else cout << "Invalid amount!\n";
    }
    virtual void withdraw(double amt) {
        if (amt > 0 && amt <= balance) { balance -= amt; cout << "Withdrawn: " << amt << endl; }
        else cout << "Invalid or insufficient balance!\n";
    }
    void display() { cout << accNo << " | " << owner << " | Balance: " << balance << endl; }
    double getBalance() { return balance; }
};

class SavingsAccount : public BankAccount { // Inheritance
public:
    SavingsAccount(string a, string o, double b) : BankAccount(a, o, b) {}
    void withdraw(double amt) override {     // Polymorphism: extra rule for savings
        if (getBalance() - amt < 500) cout << "Must keep min 500 balance!\n";
        else BankAccount::withdraw(amt);
    }
};
```
- **Encapsulation:** `balance` is `private`, modified only through validated `deposit()`/`withdraw()`.
- **Inheritance:** `SavingsAccount` reuses `accNo`, `owner`, `deposit()`, and `display()` from `BankAccount`.
- **Polymorphism:** `withdraw()` is overridden in `SavingsAccount` to enforce a minimum balance check.

---

### Q15. Explain how Data Structures (Arrays, Linked Lists, Stacks, Queues, Trees) are implemented and why efficiency matters.
- **Arrays:** Fixed-size continuous memory block (`int a[10]`); instant $O(1)$ index lookup.
- **Linked Lists:** Nodes (`struct Node` or `Node` class) storing `data + next pointer`; easy $O(1)$ insert/delete.
- **Stacks (LIFO):** Implemented via array or linked list with `push()` and `pop()` (used in undo, recursion).
- **Queues (FIFO):** Implemented via array/linked list with `enqueue()` and `dequeue()` (used in banking serials, print queues).
- **Trees:** Hierarchical nodes (`left`, `right` pointers) used in database B-Tree indexes and file folders.

**Importance:** Efficient algorithms and reusable OOP container classes (like C++ STL / Java Collections) save memory, speed up searches from minutes to milliseconds, and avoid rewriting bug-prone code.
