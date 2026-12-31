# Chapter 06: Client Server Architecture and Web Programming

> **Exam Style:** Simple, clear, and easy-to-remember points for Bangladesh Bank AD (ICT) Written Exam.

---

## A. Client-Server Architecture

### Q1. What is Client-Server Architecture? Explain its working and compare with Peer-to-Peer (P2P).
**Definition:**  
**Client-Server Architecture** is a computing model where tasks are split between **Clients** (users' devices/browsers that request services) and **Servers** (powerful computers that store data and respond to requests).

```text
[ Client (Browser / Mobile App) ] ── Request (HTTP/API) ──► [ Central Server ]
                                  ◄── Response (HTML/JSON) ─ [ + Database     ]
```

**Client-Server vs Peer-to-Peer (P2P):**

| Feature | Client-Server | Peer-to-Peer (P2P) |
|---|---|---|
| **Control** | Centralized server controls data and security | Decentralized; every computer acts as both client and server |
| **Security & Backup** | High (central access control & easy backup) | Lower (harder to control and secure) |
| **Cost & Scalability** | Higher server cost; handles millions of users cleanly | Low cost; slows down if peers leave |
| **Example** | Online banking, websites, email servers | Torrent file sharing, blockchain nodes |

---

### Q2. Explain Two-Tier, Three-Tier, and N-Tier Architecture with diagrams.
1. **Two-Tier Architecture:** Client talks **directly** to the Database Server (no middle app server).
   ```text
   [ Client (UI + Logic) ] ◄── SQL ──► [ Database Server ]
   ```
   *Pros:* Simple, fast for small office apps. *Cons:* Poor security and hard to scale for web users.

2. **Three-Tier Architecture:** Splits into **Presentation**, **Application Logic**, and **Database** tiers.
   ```text
   [ Presentation (Browser) ] ◄──► [ Application Server ] ◄──► [ Database Server ]
   ```
   *Pros:* Secure (clients never touch DB directly), scalable, easy to maintain. *(Standard for most web apps.)*

3. **N-Tier (Multi-Tier) Architecture:** Adds extra specialized layers (e.g., Load Balancer / API Gateway, Cache layer like Redis, Business Logic, Microservices, Database).  
   *Pros:* Handles massive enterprise/banking traffic with high reliability. *Cons:* More complex setup and deployment.

---

### Q3. Differentiate between a Web Server and an Application Server. Discuss Apache and Nginx.
- **Web Server:** Handles HTTP/HTTPS requests and mainly serves **static content** (HTML, CSS, images, JS files) and forwards dynamic requests. *(Examples: **Nginx**, **Apache HTTP Server**)*
- **Application Server:** Runs **business logic and dynamic code** (Python, Java, PHP, Node.js), talks to databases, manages user sessions, and sends processed results back. *(Examples: Apache Tomcat, Gunicorn, Node.js runtime, PHP-FPM)*

**Roles of Apache & Nginx:**  
- **Apache:** Flexible, modular web server widely used with PHP (`mod_php`/`.htaccess`).
- **Nginx:** High-performance, event-driven web server widely used as a **Reverse Proxy**, load balancer, and static file server for modern high-traffic apps.

---

### Q4. What is Load Balancing? Explain its types and algorithms.
**Load Balancing** distributes incoming user traffic evenly across **multiple backend servers** so no single server gets overloaded, improving speed and ensuring zero downtime if one server crashes.

**Types:**
- *Layer 4 (Transport):* Routes quickly using IP and TCP/UDP port.
- *Layer 7 (Application):* Routes smartly based on HTTP URLs, headers, or cookies.

**Common Algorithms:**
1. **Round Robin:** Sends requests to servers one by one in rotation (`Server 1 → 2 → 3 → 1`). Simple and fair when servers are equal.
2. **Least Connections:** Sends the new request to whichever server currently has the **fewest active users** (great for banking apps where some tasks take longer).
3. **IP Hash:** Uses a math hash of the user's IP address to always send that user to the **same server** (useful for keeping local session state).

---

### Q5. Explain the Request-Response Cycle in a web application.
1. User enters a URL or clicks a button in the **Web Browser**.
2. **DNS** resolves the domain name into the server's IP address.
3. Browser sends an **HTTP/HTTPS Request** (Method, URL, Headers, Body) over TCP/IP.
4. **Web Server / Reverse Proxy** receives it and passes dynamic calls to the **Application Server**.
5. **Application Server** validates auth/rules and runs **SQL queries** on the **Database**.
6. Database returns the data; Application Server builds an **HTML page or JSON response**.
7. Server sends the **HTTP Response** (Status Code `200 OK` + content) back to the browser to display.

---

## B. Web Programming Fundamentals

### Q6. Explain HTML, CSS, JavaScript and differentiate Client-Side vs Server-Side programming.
- **HTML:** Builds webpage structure (forms, headings, tables).
- **CSS:** Designs layout, colors, and mobile responsiveness.
- **JavaScript:** Makes pages interactive in the browser (click events, live form checks, API calls).

**Client-Side vs Server-Side Programming:**
- *Client-Side (JS):* Runs on user's browser; fast UI feedback, but code is visible and never trusted for security.
- *Server-Side (PHP, Java, Python, Node.js):* Runs securely on the server; handles database writes, auth checks, payments, and secrets.

---

### Q7. What is PHP? Explain how a PHP application executes from request to response.
**PHP (Hypertext Preprocessor)** is a popular open-source **server-side scripting language** embedded with HTML or used to build web backends and APIs (like WordPress and Laravel).

**Execution Process:**
Browser requests `login.php` → Web Server (Apache/Nginx) sees `.php` and passes it to the **PHP Engine (PHP-FPM)** → PHP executes logic, checks sessions, queries MySQL/PostgreSQL → PHP outputs plain HTML or JSON → Web Server sends that plain output to the browser (the user never sees the PHP source code).

---

### Q8. Explain Database Connectivity in PHP using MySQLi and PDO.
Web apps connect to databases using drivers to run queries safely:

| Feature | MySQLi (MySQL Improved) | PDO (PHP Data Objects) |
|---|---|---|
| **Databases Supported** | **MySQL / MariaDB only** | **12+ databases** (MySQL, PostgreSQL, SQLite, Oracle) |
| **API Style** | Both Procedural and Object-Oriented | Object-Oriented only |
| **Prepared Statements** | Supported (`?` placeholders) | Supported (`?` and `:named` placeholders — cleaner) |
| **Portability** | Tied to MySQL | Easy to switch databases without rewriting all queries |

---

### Q9. Differentiate between Cookies and Sessions. How are sessions used for authentication?

| Feature | Cookie | Session |
|---|---|---|
| **Where Stored** | Inside the **user's browser** | On the **server** (browser only holds a random Session ID) |
| **Security** | Less safe (user can view/edit unless signed/encrypted) | Much safer (sensitive data never leaves server) |
| **Size & Expiry** | Small (~4 KB); persists for days/months | Larger; ends on logout or idle timeout |

**How Sessions Maintain Login State:**  
User logs in with password/OTP → Server verifies credentials, creates a session record (`user_id`, `role`), and sends a random **Session ID** inside an `HttpOnly`, `Secure` cookie → On every next click, the browser sends that Session ID cookie automatically so the server knows the user is still logged in.

---

### Q10. Explain RESTful APIs, HTTP methods, status codes, JSON, and API Authentication.
- **RESTful Web Service:** Stateless server endpoints using standard URLs (`/api/accounts/101`), **HTTP methods** (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`), **Status Codes** (`200`, `201`, `400`, `401`, `403`, `404`, `500`), and **JSON** payloads.
- **API Authentication:** Verifies who is calling the API using **API Keys**, **JWT (JSON Web Tokens — Bearer token)**, or **OAuth 2.0** (never send raw passwords on every API call).

---

## C. Web Application Development

### Q11. Explain the MVC (Model-View-Controller) architectural pattern and its advantages.
**MVC** divides an application into 3 cleanly separated parts:
1. **Model:** Manages **data, database queries, and business logic** (e.g., `AccountModel` checking balance).
2. **View:** The **User Interface (UI)** shown to the user (HTML/CSS/templates).
3. **Controller:** The **traffic coordinator**—receives user requests, asks the Model to update/fetch data, and tells the View what to display.

**Advantages:** Clean code separation, multiple developers can work on UI and backend at the same time, easier testing, and simple long-term maintenance.

---

### Q12. What is AJAX? Explain how it works, its advantages, and applications.
**AJAX (Asynchronous JavaScript and XML/JSON)** allows a webpage to send and receive data from a server **in the background without reloading the entire page**.

**How It Works:** User clicks or types → JavaScript (`fetch()` / `XMLHttpRequest`) sends an async request to server API → Server returns JSON → JavaScript updates only the needed section of the webpage.  
**Advantages:** Faster, smoother user experience, saves bandwidth.  
**Applications:** Live search suggestions, checking username availability, live account balance refresh, and web chat boxes.

---

## D. Practical and Analytical Questions

### Q13. What is ORM? Differentiate between ORM and Raw SQL queries.
**ORM (Object-Relational Mapping)** is a tool/library (e.g., Hibernate, Prisma, Eloquent, Django ORM) that lets developers work with database tables using **programming objects and methods** instead of writing raw SQL strings everywhere.

| Feature | ORM | Raw SQL Queries |
|---|---|---|
| **Ease & Speed** | Faster development; writes boilerplate CRUD & prevents SQLi automatically | More manual code, harder to maintain for big models |
| **Performance** | Slight overhead on very complex joins | **Fastest** and gives full control over query optimization |
| **Portability** | Easy to switch between MySQL/PostgreSQL | SQL syntax may depend on specific DB features |

---

### Q14. Explain developing and deploying a Bank Customer Service Portal using Three-Tier Architecture.
1. **Front-End (HTML, CSS, JS):** Build a responsive mobile-first UI with AJAX/fetch calls and client-side input validation.
2. **Server-Side Programming (PHP/Java/Python):** Implement business rules, server validation, and error handling inside a structured MVC backend.
3. **Database Design & MySQL Integration:** Design normalized (3NF) tables (`customers`, `accounts`, `transactions`, `tickets`) connected via **PDO/prepared statements**.
4. **REST API Development:** Expose clean JSON APIs (`/api/v1/...`) with standard HTTP methods and status codes.
5. **Authentication & Session Management:** Use salted password hashing (bcrypt/Argon2), **MFA (OTP)**, and secure `HttpOnly` sessions or short-lived JWTs.
6. **App & Web Server Configuration:** Run **Nginx** as a reverse proxy (HTTPS/TLS 1.3) forwarding dynamic calls to the application server (PHP-FPM / Tomcat / Gunicorn).
7. **Load Balancing & Performance:** Place a **Load Balancer** across multiple app servers, enable DB indexing, and cache static assets/queries.
8. **Security, Backup & Maintenance:** Enable WAF, SQLi/XSS/CSRF protections, SIEM logging, automated encrypted daily backups, and regular security patches.

---

### Q15. What is Microservices Architecture? Compare Monolithic vs Microservices and explain key components.
**Microservices Architecture** breaks a large application into **small, independent services** (e.g., Auth Service, Payment Service, Notification Service), each running in its own process with its own database and communicating over APIs.

| Feature | Monolithic Architecture | Microservices Architecture |
|---|---|---|
| **Structure** | Single unified codebase & database | Collection of small independent services |
| **Scaling** | Must scale the entire app together | Scale only the busy service (e.g., Payment Service) |
| **Maintenance & Failure** | Easy to start; one bug can crash the whole app | Fault-isolated; one service update won't stop others, though harder to manage |

**Key Components:**
- **API Gateway:** Single entry point for clients that handles routing, authentication, and rate limiting.
- **Service Discovery:** Registry (like Consul/Kubernetes DNS) that tracks the live IP/port of every microservice.
- **Containerization (Docker/Kubernetes):** Packages each microservice cleanly so it starts fast and scales automatically.
- **Inter-Service Communication:** Services talk synchronously via **REST/gRPC** or asynchronously via **message queues (Kafka/RabbitMQ)**.
