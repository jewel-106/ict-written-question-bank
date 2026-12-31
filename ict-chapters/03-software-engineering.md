# Chapter 03: Software Engineering

> **Exam Style:** Simple, clear, and easy-to-remember points for Bangladesh Bank AD (ICT) Written Exam.

---

## A. Software Engineering Fundamentals

### Q1. What is Software Engineering? Explain its objectives, principles, and SDLC phases.
**Software Engineering** is the systematic, disciplined approach to designing, building, testing, and maintaining reliable, high-quality software on time and within budget.

**Objectives & Principles:** Deliver bug-free software, keep costs predictable, build modular/reusable systems, and maintain clear documentation.

**SDLC (Software Development Life Cycle) Phases:**
1. **Planning & Feasibility:** Define goals, budget, timeline, and check if the project is practical.
2. **Requirement Analysis:** Gather user needs and write the SRS document.
3. **System Design:** Plan database ER diagrams, UI wireframes, and architecture.
4. **Implementation (Coding):** Developers write the actual code.
5. **Testing:** Find and fix bugs before users see the software.
6. **Deployment:** Launch the software onto live servers for users.
7. **Maintenance:** Fix post-launch bugs, apply security patches, and add updates.

---

### Q2. Explain Software Development Models and compare Waterfall vs Agile.
1. **Waterfall Model:** Linear step-by-step flow (`Requirements → Design → Code → Test → Deploy`). *Pros:* Simple, well-documented. *Cons:* Hard to go back if requirements change. *Use:* Fixed, clear government projects.
2. **Prototyping Model:** Quickly builds a rough working sample (*prototype*) for user feedback before building the real system. *Pros:* Clarifies unclear needs early. *Cons:* Users may mistake prototype for final product.
3. **Incremental Model:** Builds and delivers the system piece by piece (e.g., Login first, then Transfers, then Loans). *Pros:* Fast early value. *Cons:* Needs clean upfront architecture.
4. **Spiral Model:** Combines iterative building with **strict Risk Analysis** in every loop. *Pros:* Best for huge, high-risk systems. *Cons:* Expensive and complex.
5. **Agile Model:** Builds software in short 1–4 week cycles (*Sprints*) with constant customer feedback and teamwork. *Pros:* Adapts easily to changes, fast delivery. *Cons:* Less formal documentation if unmanaged.

**Waterfall vs Agile:** Waterfall is rigid, sequential, and delivers only at the end; Agile is flexible, iterative, and delivers working updates every few weeks.

---

### Q3. What is Requirement Engineering? Explain Functional vs Non-Functional requirements and steps.
**Requirement Engineering** is discovering, documenting, and verifying what a software system must do:
- **Functional Requirements:** *What* the system does (*"A customer can transfer money using OTP"*).
- **Non-Functional Requirements:** *How well* it performs (*"Page loads in under 2 seconds, supports 99.99% uptime, uses TLS 1.3"*).

**Major Steps:**
1. **Elicitation:** Gather needs via interviews, surveys, and observing users.
2. **Analysis:** Resolve conflicts and prioritize requirements.
3. **Specification:** Write them clearly into the SRS document.
4. **Validation:** Review with clients to verify nothing is wrong or missing.

---

### Q4. What is an SRS document? Explain its objectives, characteristics, and components.
An **SRS (Software Requirements Specification)** is the official agreement document describing everything the software must do and how it must perform before coding begins.

- **Characteristics of a Good SRS:** Complete, Correct, Unambiguous (clear single meaning), Consistent, Verifiable, and Modifiable.
- **Components:** Introduction/Scope, Functional Requirements, Non-Functional Requirements (Security/Performance), External Interfaces, and Constraints.
- **Why Important:** Prevents costly misunderstandings between client and developers, guides designers/testers, and serves as a clear project blueprint.

---

### Q5. What is a Feasibility Study? Explain its 5 types with examples.
A **Feasibility Study** checks whether a proposed software project is realistic and worth building before investing heavy money:
1. **Technical Feasibility:** Do we have the right tech, servers, and skilled developers? *(e.g., Can the bank's servers handle real-time mobile banking?)*
2. **Economic Feasibility:** Do expected benefits outweigh costs (ROI)? *(e.g., Will automating loan forms save more money than software cost?)*
3. **Operational Feasibility:** Will staff and customers actually use the new system smoothly?
4. **Legal Feasibility:** Does it follow laws and regulations? *(e.g., Bangladesh Bank data privacy & e-KYC rules)*
5. **Schedule Feasibility:** Can it realistically be finished before the deadline?

---

## B. Software Design and Development

### Q6. Explain Software Design Principles. Why are High Cohesion and Low Coupling desirable?
- **Abstraction:** Focus on key features while hiding complex code details.
- **Modularity:** Break a big app into smaller, independent modules (Auth, Billing, Reports).
- **Information Hiding:** Keep internal module data private so outside code cannot break it.
- **Cohesion:** How closely the tasks *inside* one single module belong together.
- **Coupling:** How strongly *different* modules depend on each other.

**Why High Cohesion & Low Coupling Are Desirable:**  
When each module focuses on **one clear job (High Cohesion)** and depends **very little on other modules (Low Coupling)**, changing or fixing one feature won't accidentally break the rest of the software—making it easy to test, reuse, and scale.

---

### Q7. Explain 5 UML Diagrams and draw a Use Case Diagram for an Online Banking System.
**UML (Unified Modeling Language)** is a visual standard for drawing software designs:
1. **Use Case Diagram:** Shows *who* uses the system (Actors) and *what* actions they perform.
2. **Class Diagram:** Shows system classes, attributes, methods, and relationships (static structure).
3. **Sequence Diagram:** Shows step-by-step message order between objects over time.
4. **Activity Diagram:** Flowchart showing workflow steps and decisions.
5. **State Machine Diagram:** Shows how an object changes states (e.g., `Pending → Paid → Refunded`).

**Use Case Diagram — Online Banking System:**
```text
                   ┌───────────────────────────────┐
                   │     Online Banking System     │
                   │                               │
  (Customer) ──────┼──► ( Login / MFA )            │
      │            │                               │
      ├────────────┼──► ( Check Balance )          │
      ├────────────┼──► ( Transfer Funds ) ◄───────┼─── (Bank Admin / Auditor)
      │            │          │ <<include>>        │          │
      │            │          ▼                    │          │
      │            │    ( Verify OTP )             │          │
      └────────────┼──► ( Pay Utility Bills )      │          │
                   │                               │          │
                   │    ( Manage Accounts / Logs ) ◄──────────┘
                   └───────────────────────────────┘
```

---

### Q8. Explain Object-Oriented Software Development (OOSD) and its advantages.
OOSD applies OOP concepts across analysis, design, and coding:
- **Encapsulation** hides sensitive fields (`balance`) inside classes.
- **Inheritance** lets specialized classes (`FixedDeposit`) reuse common `Account` logic.
- **Abstraction** defines clean interfaces without exposing internal database code.
- **Polymorphism** lets one common method (`calculateFee()`) adapt to different account types.

**Advantages:** Faster development through code reuse, cleaner modular structure, easier updates, and better alignment with real-world business objects.

---

### Q9. What is Software Testing? Explain its 4 levels and Alpha vs Beta Testing.
**Software Testing** verifies that software works correctly and finds defects before release.

1. **Unit Testing:** Tests individual functions or classes in isolation (by developers).
2. **Integration Testing:** Tests whether connected modules/APIs work smoothly together.
3. **System Testing:** Tests the complete end-to-end application against the SRS.
4. **Acceptance Testing (UAT):** Final check by the client/users to confirm the software is ready for live use.

**Alpha vs Beta Testing:**
- **Alpha Testing:** Done *in-house* by internal QA/staff at the developer's office before public release.
- **Beta Testing:** Done by *real external users* in real environments before final launch to catch unexpected issues.

---

### Q10. Differentiate Black-Box vs White-Box Testing and explain key techniques.

| Feature | Black-Box Testing | White-Box Testing |
|---|---|---|
| **Focus** | Tests inputs & outputs **without seeing internal code** | Tests internal **code logic, branches, and paths** |
| **Who Does It** | QA Testers / End Users | Developers |

- **Black-Box Techniques:**
  - *Equivalence Partitioning:* Divides inputs into valid/invalid groups so you test one sample per group (e.g., age `18–60` valid; `<18` and `>60` invalid).
  - *Boundary Value Analysis:* Tests edge limits where bugs hide (`17, 18, 19` and `59, 60, 61`).
- **White-Box Techniques:**
  - *Statement Coverage:* Every line of code executes at least once.
  - *Branch Coverage:* Every `if (true)` and `else (false)` path executes.
  - *Path Coverage:* Every possible route through all conditions in a function executes.

---

## C. Software Quality and Project Management

### Q11. Differentiate Verification vs Validation and explain Quality Control activities.
- **Verification ("Are we building the product right?"):** Checks documents, designs, and code against specs *without running the software* (static).
- **Validation ("Are we building the right product?"):** Runs the actual software to check if it truly satisfies the user's real needs (dynamic).

**Quality Control Activities:**
- **Reviews & Walkthroughs:** Informal team meetings where authors walk peers through docs/code to spot early flaws.
- **Inspections:** Formal, checklist-based review led by a moderator to find and record defects strictly.
- **Testing:** Executing the software to catch runtime and functional bugs.

---

### Q12. Explain the 4 types of Software Maintenance and legacy system challenges.
1. **Corrective Maintenance:** Fixing bugs found after launch (e.g., fixing a wrong fee calculation).
2. **Adaptive Maintenance:** Updating software to work in a new environment (e.g., new OS, new Bangladesh Bank tax rule).
3. **Perfective Maintenance:** Improving speed, UI, or adding new user-requested features.
4. **Preventive Maintenance:** Cleaning old code (*refactoring*) and patching risks before future failures happen.

**Legacy System Challenges:** Outdated languages/hardware, missing documentation, original developers gone, and high risk of breaking critical banking processes during edits.

---

### Q13. Explain Software Project Management and Gantt Charts, PERT, and CPM.
**Software Project Management** coordinates people, budget, and time to deliver projects successfully through **Planning** (scope/cost), **Scheduling** (timelines), **Resource Allocation** (assigning developers/tools), and **Monitoring** (tracking progress).

- **Gantt Chart:** A simple horizontal bar chart showing project tasks against a calendar timeline (great for tracking deadlines visually).
- **PERT (Program Evaluation and Review Technique):** Uses optimistic, normal, and pessimistic time estimates to schedule projects with uncertain durations.
- **CPM (Critical Path Method):** Finds the **longest dependent chain of tasks** (*Critical Path*)—any delay on this path delays the entire project launch.

---

### Q14. Explain Software Risk Management, SQA, and quality factors.
**Risk Management Steps:**
1. **Identification** (list risks like staff leaving or server crash) → 2. **Analysis** (estimate likelihood & impact) → 3. **Prioritization** (rank top risks) → 4. **Mitigation** (plan backups/training) → 5. **Monitoring** (watch risks regularly).

**SQA (Software Quality Assurance):** Ensures proper processes and standards are followed throughout SDLC to guarantee high-quality output.  
**Quality Factors:** **Reliability** (runs without crashing), **Maintainability** (easy to fix/update), **Usability** (easy to learn/use), **Efficiency** (fast, low CPU/RAM), and **Portability** (runs across different OS/servers).

---

### Q15. Explain Version Control (Git/GitHub), Agile, Scrum, CI/CD, and DevOps.
- **Version Control System (VCS):** Tracks every change made to source code over time so teams can collaborate without overwriting each other and revert mistakes easily.
  - **Git & GitHub:** Git tracks local history; GitHub hosts repositories online for team collaboration and code reviews.
  - **Branching, Merging & Conflicts:** Developers work on separate **branches** (e.g., `feature-login`), then **merge** into `main` via Pull Requests; if two people edited the same line, they resolve the **merge conflict** cleanly before merging.
- **Agile & Scrum:** Agile is the flexible mindset; **Scrum** is a popular Agile framework using fixed 2-week **Sprints**, a Product Backlog, Daily Standups, and Sprint Reviews.
- **CI (Continuous Integration):** Automatically builds and runs tests every time code is pushed so bugs are caught within minutes.
- **CD (Continuous Delivery/Deployment):** Automatically prepares or deploys tested code to staging/production safely.
- **DevOps:** Unites Development and IT Operations through automation, containers, CI/CD, and monitoring to ship reliable updates faster.
