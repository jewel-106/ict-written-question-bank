# Chapter 02: Digital Logic & Algorithms

> **Exam Style:** Simple, clear, and easy-to-remember points for Bangladesh Bank AD (ICT) Written Exam.

---

## A. Digital Logic Fundamentals

### Q1. Number Systems, Conversions, and 1's / 2's Complement.
- **Decimal (Base 10):** Digits `0–9` (everyday math).
- **Binary (Base 2):** Digits `0, 1` (computer hardware language).
- **Octal (Base 8):** Digits `0–7` (each octal digit = 3 binary bits).
- **Hexadecimal (Base 16):** Digits `0–9` and `A–F` (`10–15`; each hex digit = 4 binary bits).

**Solved Conversions:**
1. **$(101101.101)_2$ to Decimal:**
   - Integer part: $1\cdot2^5 + 0\cdot2^4 + 1\cdot2^3 + 1\cdot2^2 + 0\cdot2^1 + 1\cdot2^0 = 32 + 0 + 8 + 4 + 0 + 1 = 45$
   - Fractional part: $1\cdot2^{-1} + 0\cdot2^{-2} + 1\cdot2^{-3} = 0.5 + 0 + 0.125 = 0.625$
   - **Answer:** $(45.625)_{10}$

2. **$(245)_{10}$ to Binary** *(repeatedly divide by 2, read remainders bottom-up)*:
   - $245\div2=122$ (R `1`), $122\div2=61$ (R `0`), $61\div2=30$ (R `1`), $30\div2=15$ (R `0`), $15\div2=7$ (R `1`), $7\div2=3$ (R `1`), $3\div2=1$ (R `1`), $1\div2=0$ (R `1`).
   - **Answer:** $(11110101)_2$

3. **$(3\text{AF})_{16}$ to Binary and Decimal:**
   - *Binary* (4 bits per hex digit: `3=0011`, `A=1010`, `F=1111`): **$(001110101111)_2$** = **$(1110101111)_2$**
   - *Decimal:* $3\times16^2 + 10\times16^1 + 15\times16^0 = 768 + 160 + 15 =$ **$(943)_{10}$**

**1's and 2's Complement (used to represent negative numbers in computers):**
- **1's Complement:** Flip every bit (`0 → 1`, `1 → 0`). *Example:* `0101` (`+5`) → **`1010`** (`-5`).
- **2's Complement:** Take 1's complement and **add `1`**. *Example:* `1010 + 1 =` **`1011`** (`-5`). (Advantage: has only one representation for `0` and makes binary subtraction easy.)

---

### Q2. Boolean Algebra & Proof of De Morgan's Theorems.
**Boolean Algebra** deals with binary variables (`0` and `1`) and logic operations (`AND`, `OR`, `NOT`) used to design digital circuits.

**Fundamental Laws:**
- Identity: $A + 0 = A$, $A \cdot 1 = A$
- Null/Dominance: $A + 1 = 1$, $A \cdot 0 = 0$
- Idempotent: $A + A = A$, $A \cdot A = A$
- Complement: $A + A' = 1$, $A \cdot A' = 0$
- Commutative, Associative, and Distributive: $A(B+C) = AB+AC$; $A + BC = (A+B)(A+C)$

**De Morgan's Theorems (Truth Table Proof):**
1. **$(A + B)' = A' \cdot B'$**  &nbsp;&nbsp;&nbsp;&nbsp; 2. **$(A \cdot B)' = A' + B'$**

| $A$ | $B$ | $A'$ | $B'$ | $(A+B)'$ | $A'\cdot B'$ | $(A\cdot B)'$ | $A'+B'$ |
|---|---|---|---|---|---|---|---|
| 0 | 0 | 1 | 1 | **1** | **1** | **1** | **1** |
| 0 | 1 | 1 | 0 | **0** | **0** | **1** | **1** |
| 1 | 0 | 0 | 1 | **0** | **0** | **1** | **1** |
| 1 | 1 | 0 | 0 | **0** | **0** | **0** | **0** |

Since columns $(A+B)' = A'\cdot B'$ and $(A\cdot B)' = A'+B'$ match in every row, both theorems are proved.

---

### Q3. Logic Gates, Universal Gates, and Implementing AND/OR/NOT using only NAND.
| Gate | Expression | Output Rule (`A, B`) |
|---|---|---|
| **AND** | $A \cdot B$ | `1` only if **both** inputs are `1` (`00→0, 01→0, 10→0, 11→1`) |
| **OR** | $A + B$ | `1` if **at least one** input is `1` (`00→0, 01→1, 10→1, 11→1`) |
| **NOT** | $A'$ | Inverts input (`0→1, 1→0`) |
| **NAND** | $(A \cdot B)'$ | `0` only if both are `1` (`00→1, 01→1, 10→1, 11→0`) |
| **NOR** | $(A + B)'$ | `1` only if both are `0` (`00→1, 01→0, 10→0, 11→0`) |
| **XOR** | $A \oplus B$ | `1` when inputs are **different** (`00→0, 01→1, 10→1, 11→0`) |
| **XNOR** | $(A \oplus B)'$ | `1` when inputs are **same** (`00→1, 01→0, 10→0, 11→1`) |

**Why NAND & NOR are Universal Gates:** Any basic logic gate (`NOT`, `AND`, `OR`) or complex digital circuit can be built using *only* NAND gates or *only* NOR gates—cutting chip manufacturing cost.

**Implementing Basic Gates Using Only NAND:**
- **NOT ($A'$):** Connect both inputs of one NAND gate to `A` → `(A · A)' = A'`.
- **AND ($A \cdot B$):** Feed `A, B` into a NAND gate, then pass output through a NAND-NOT gate → `((A · B)')' = A · B`.
- **OR ($A + B$):** Invert `A` and `B` using two NAND-NOT gates (`A'`, `B'`), then feed them into a third NAND gate → `(A' · B')' = A + B`.

---

### Q4. Simplify $F(A,B,C) = A'B + AB + AB'$ and explain why simplification matters.
$$F(A,B,C) = A'B + AB + AB'$$
$$= B(A' + A) + AB' \quad [\text{Distributive Law}]$$
$$= B(1) + AB' \quad [A' + A = 1]$$
$$= B + AB' \quad [B \cdot 1 = B]$$
$$= (B + A)(B + B') \quad [\text{Distributive Law: } X + YZ = (X+Y)(X+Z)]$$
$$= (A + B)(1) = A + B$$

**Answer:** $F = A + B$

**Importance of Simplification:** Reduces the number of logic gates needed—making circuits cheaper, smaller, faster (less delay), and lower in power consumption.

---

### Q5. What is a Karnaugh Map (K-Map)? Explain 3-variable and 4-variable K-Maps with an example.
A **Karnaugh Map (K-Map)** is a visual grid method used to simplify Boolean expressions without tricky algebra, by grouping adjacent `1`s in powers of 2 (`1, 2, 4, 8`).
- **3-Variable K-Map:** Has $2^3 = 8$ cells (rows `A = 0, 1`; columns `BC = 00, 01, 11, 10` in Gray Code order).
- **4-Variable K-Map:** Has $2^4 = 16$ cells (rows `AB = 00, 01, 11, 10`; columns `CD = 00, 01, 11, 10`).
- **Don't-Care Conditions (`d` or `X`):** Input combinations that never happen in practice; can be treated as `1` *only* if they help make a larger group, or `0` otherwise.

**Example (3-Variable):** Simplify $F(A,B,C) = \sum m(1, 3, 7) + d(5)$:
```text
      BC
  A    00  01  11  10
  0  | 0 | 1 | 1 | 0 |
  1  | 0 | X | 1 | 0 |
```
Grouping the 4 cells `(m1, m3, m5(X), m7)` gives $C$ (since `A` changes and `B` changes, only `C = 1` stays constant). So **$F = C$**.

---

## B. Digital Circuit Design

### Q6. Explain Combinational Circuits and their building blocks.
A **Combinational Circuit** is a logic circuit whose output depends **only on its current inputs** (no memory or clock). *Applications:* Arithmetic units (ALU), data routing, decoding.

1. **Half Adder:** Adds 2 bits (`A, B`) → `Sum = A ⊕ B`, `Carry = A · B`.
2. **Full Adder:** Adds 3 bits (`A, B, Cin`) → `Sum = A ⊕ B ⊕ Cin`, `Cout = AB + Cin(A ⊕ B)`.
3. **Half Subtractor:** Subtracts 2 bits (`A - B`) → `Diff = A ⊕ B`, `Borrow = A' · B`.
4. **Full Subtractor:** Subtracts 3 bits (`A - B - Bin`) → `Diff = A ⊕ B ⊕ Bin`, `Bout = A'B + Bin(A ⊕ B)'`.
5. **Multiplexer (MUX — Many-to-One):** Selects 1 out of $2^n$ input lines using $n$ select lines and forwards it to a single output.
6. **Demultiplexer (DEMUX — One-to-Many):** Takes 1 input and routes it to one of $2^n$ output lines based on select lines.
7. **Encoder:** Converts $2^n$ input lines into an $n$-bit binary code (e.g., Decimal-to-BCD).
8. **Decoder:** Converts an $n$-bit binary code into $2^n$ distinct output lines (e.g., memory address selection).

---

### Q7. Differentiate Combinational vs Sequential Circuits and explain SR, JK, D, and T Flip-Flops.
- **Combinational:** Output depends *only on present inputs*; no memory, no feedback, no clock.
- **Sequential:** Output depends on *present inputs AND past state (memory)*; uses Flip-Flops and a Clock signal.

**Flip-Flops** (1-bit memory elements):
1. **SR Flip-Flop (Set–Reset):** `S=1, R=0 → Q=1` (Set); `S=0, R=1 → Q=0` (Reset); `S=0, R=0 → No change`; `S=1, R=1 → Invalid/Forbidden`.
2. **JK Flip-Flop:** Fixes SR's invalid state! `J=1, K=1` **toggles** the output (`Q'`); `J=1,K=0 → 1`; `J=0,K=1 → 0`; `J=0,K=0 → No change`.
3. **D Flip-Flop (Data/Delay):** Has 1 input `D`; output simply follows input (`Q_next = D`) on clock edge—used in **registers & RAM**.
4. **T Flip-Flop (Toggle):** `T=0 → No change`; `T=1 → Toggles (Q')`—widely used in **counters**.

---

### Q8. Explain Registers (SISO, SIPO, PISO, PIPO) and Synchronous vs Asynchronous Counters.
A **Register** is a group of flip-flops working together to store multiple bits (e.g., an 8-bit or 64-bit word).

**Shift Registers:**
- **SISO (Serial-In Serial-Out):** Data enters 1 bit at a time and leaves 1 bit at a time (time delay).
- **SIPO (Serial-In Parallel-Out):** Data enters serially, read out all bits at once (serial-to-parallel converter).
- **PISO (Parallel-In Serial-Out):** Loaded all bits at once, shifted out bit-by-bit (parallel-to-serial converter).
- **PIPO (Parallel-In Parallel-Out):** Loaded and read all bits simultaneously (fast storage buffer).

**Counters** (count clock pulses):
- **Asynchronous (Ripple) Counter:** Only the first flip-flop gets the main clock; each next flip-flop is triggered by the previous one's output. *(Simple, but slower due to ripple delay.)*
- **Synchronous Counter:** All flip-flops share the **exact same clock pulse** simultaneously. *(Much faster, accurate; used in CPUs, digital clocks, timers.)*

---

### Q9. Design a 4-to-1 Multiplexer and a 3-to-8 Decoder with applications.
- **4-to-1 Multiplexer (MUX):** Has 4 data inputs ($I_0, I_1, I_2, I_3$), 2 select lines ($S_1, S_0$), and 1 output $Y$:
  $$Y = S_1'S_0'I_0 + S_1'S_0I_1 + S_1S_0'I_2 + S_1S_0I_3$$
  (`00` picks $I_0$, `01` picks $I_1$, `10` picks $I_2$, `11` picks $I_3$).
- **3-to-8 Decoder:** Takes 3 binary inputs ($A, B, C$) and activates **exactly 1** of 8 outputs ($D_0$ to $D_7$): $D_0 = A'B'C'$, $D_1 = A'B'C$, ..., $D_7 = ABC$.

**Applications:** MUX selects ALU inputs/buses and builds logic functions; Decoders select RAM memory locations, CPU instruction opcodes, and 7-segment displays.

---

### Q10. Explain CPU components and how logic gates/arithmetic circuits run CPU operations.
1. **ALU (Arithmetic Logic Unit):** Performs math (`+`, `-`, `*`) using Adders/Subtractors and logic (`AND`, `OR`, `NOT`, comparisons) using logic gates.
2. **Control Unit (CU):** Fetches instructions from RAM, decodes opcodes (using Decoders), and sends timing/control signals to ALU, registers, and memory.
3. **Registers:** Tiny, ultra-fast CPU storage (PC, IR, Accumulator) built from D Flip-Flops.

Every CPU instruction is broken into binary pulses passed through Adders, Multiplexers, Decoders, and Flip-Flops inside the ALU and Control Unit.

---

## C. Algorithms and Complexity

### Q11. What is an Algorithm? Find the largest of 3 numbers and compare Algorithm, Pseudocode, and Flowchart.
An **Algorithm** is a finite, step-by-step set of clear instructions to solve a problem.  
**Characteristics of a Good Algorithm:** Clear/unambiguous, finite steps, defined inputs, at least one output, and effective (runs fast).

**Algorithm (Largest of 3 numbers `A, B, C`):**
1. Start.
2. Input `A, B, C`.
3. If `A >= B` and `A >= C`, print `A`.
4. Else if `B >= C`, print `B`.
5. Else print `C`.
6. Stop.

**Flowchart:**
```text
[Start] ──► [Input A, B, C] ──► <A >= B & A >= C?> ──Yes──► [Print A] ──► [Stop]
                                       │ No                                  ▲
                                       ▼                                     │
                                   <B >= C?> ──Yes──► [Print B] ─────────────┤
                                       │ No                                  │
                                       └────────────► [Print C] ─────────────┘
```
- **Algorithm:** Plain-language step-by-step logic.
- **Pseudocode:** Structured code-like text (easy to turn into Python/C++).
- **Flowchart:** Visual diagram using standard shapes (Ovals, Diamonds, Rectangles).

---

### Q12. Explain Time/Space Complexity and Big-O, Big-Omega, and Big-Theta notations.
- **Time Complexity:** How the running time of an algorithm grows as input size $n$ grows.
- **Space Complexity:** How much extra memory (RAM) an algorithm needs as $n$ grows.

**Asymptotic Notations:**
- **Big-O ($O$):** **Worst-case / Upper bound** (maximum time an algorithm can take).
- **Big-Omega ($\Omega$):** **Best-case / Lower bound** (minimum time it takes).
- **Big-Theta ($\Theta$):** **Tight / Average bound** (exact growth rate from both sides).

**Common Complexities:**
- **Linear Search:** $O(n)$ (checks items one by one).
- **Binary Search:** $O(\log n)$ (halves the search space each step).
- **Nested Loops (2 loops of size $n$):** $O(n^2)$ ($n \times n$ iterations).

---

### Q13. Explain Linear Search vs Binary Search and write the Binary Search algorithm.
- **Linear Search:** Checks every element from start to end; works on **any** (unsorted) array. Time: $O(n)$.
- **Binary Search:** Works **only on sorted** arrays; compares target with the middle element and discards half the array each step. Time: $O(\log n)$ (much faster).

**Binary Search Algorithm (Sorted Array `arr[0..n-1]`, target `key`):**
```text
low = 0, high = n - 1
while low <= high:
    mid = (low + high) / 2
    if arr[mid] == key: return mid
    else if arr[mid] < key: low = mid + 1
    else: high = mid - 1
return -1 (not found)
```

---

### Q14. Explain the 5 Sorting Algorithms and compare their Time Complexities.
1. **Bubble Sort:** Repeatedly compares neighbors and swaps if out of order; largest bubbles to the end (`[5,1,4] → [1,4,5]`).
2. **Selection Sort:** Repeatedly finds the smallest unsorted element and puts it at the front.
3. **Insertion Sort:** Picks each element and inserts it into its proper place in the already-sorted left side (like sorting playing cards).
4. **Merge Sort:** Splits array into halves recursively, sorts each half, and merges them cleanly (*Divide & Conquer*).
5. **Quick Sort:** Picks a **pivot**, puts smaller items left and larger items right, and sorts both sides recursively.

| Algorithm | Best Case | Average Case | Worst Case |
|---|---|---|---|
| **Bubble Sort** | $O(n)$ | $O(n^2)$ | $O(n^2)$ |
| **Selection Sort** | $O(n^2)$ | $O(n^2)$ | $O(n^2)$ |
| **Insertion Sort** | $O(n)$ | $O(n^2)$ | $O(n^2)$ |
| **Merge Sort** | $O(n \log n)$ | $O(n \log n)$ | $O(n \log n)$ |
| **Quick Sort** | $O(n \log n)$ | $O(n \log n)$ | $O(n^2)$ |

---

### Q15. Explain the 5 Algorithm Design Techniques and Recursion vs Iteration.
1. **Divide and Conquer:** Split problem into independent sub-problems, solve them, and combine results (*Examples: Merge Sort, Quick Sort, Binary Search*).
2. **Greedy Method:** Always make the best local choice right now hoping for the global best (*Examples: Dijkstra's shortest path, Coin Change with standard coins, Kruskal's MST*).
3. **Dynamic Programming (DP):** Break into overlapping sub-problems and **save/memoize** results so nothing is calculated twice (*Examples: Fibonacci DP, 0/1 Knapsack*).
4. **Backtracking:** Try a path step-by-step; if it leads to a dead end, step back and try another (*Examples: N-Queens, Sudoku*).
5. **Recursion:** Solve a big problem by calling the same function on a smaller input until reaching the base case (*Examples: Tree traversal, Factorial*).

**Recursion vs Iteration:** Recursion gives shorter, cleaner code for trees and Divide & Conquer, while Iteration uses loops (`for`/`while`), runs faster, and saves stack memory. Choosing the right technique turns slow brute-force solutions ($O(2^n)$ or $O(n^2)$) into fast, scalable ones ($O(n \log n)$ or $O(n)$).
