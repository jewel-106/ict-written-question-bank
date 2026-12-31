# Chapter 09: Web Technology and Cybersecurity

> **Exam Style:** Simple, clear, and easy-to-remember points for Bangladesh Bank AD (ICT) Written Exam.

---

## A. Web Technology Fundamentals

### Q1. What is Web Technology? Explain WWW architecture and key components.
**Web Technology** refers to the tools, languages, and protocols used to build, deliver, and interact with websites and web apps over the internet.

**Architecture of the World Wide Web (WWW):**  
It works on a **Client–Server model**:
1. **Web Browser (Client):** Software (Chrome, Firefox) that requests web pages and renders HTML/CSS/JS for the user.
2. **URL (Uniform Resource Locator):** The unique web address of a resource (e.g., `https://www.bb.org.bd/index.html`).
3. **DNS:** Translates the domain name in the URL into the server's IP address.
4. **HTTP / HTTPS:** The communication protocol used between browser and server (**HTTPS** adds SSL/TLS encryption).
5. **Web Server:** Hardware/software (Nginx, Apache) that receives requests, runs server logic or fetches files, and sends back the web page response.

---

### Q2. Differentiate between Static and Dynamic Websites. Explain Client-Side vs Server-Side scripting.

| Feature | Static Website | Dynamic Website |
|---|---|---|
| **Content** | Fixed; shows the exact same page to every visitor | Changes based on user, login, or database data |
| **Database** | No database needed | Uses a database (MySQL, PostgreSQL) |
| **Speed & Cost** | Very fast and cheap to host | Needs server processing; higher hosting cost |
| **Examples** | Portfolio, simple company brochure site | Online banking portal, e-commerce, Facebook |

- **Client-Side Scripting:** Code runs inside the **user's browser** to handle UI, animations, and instant form checks. *(Examples: JavaScript, TypeScript, React)*
- **Server-Side Scripting:** Code runs on the **web server** to check logins, talk to the database, and enforce security rules. *(Examples: PHP, Node.js, Python, Java, C#)*

---

### Q3. Explain HTML, CSS, and JavaScript. Differentiate HTML5 from earlier HTML.
- **HTML (Structure):** Defines the skeleton and content of a webpage (headings, paragraphs, forms, buttons, tables).
- **CSS (Styling):** Controls visual appearance (colors, fonts, layouts, responsive mobile sizing).
- **JavaScript (Behavior):** Adds interactivity (validating forms, fetching API data without reload, updating charts).

**HTML5 vs Earlier HTML:**
- HTML5 supports native `<audio>` and `<video>` tags without needing Flash plugins.
- Introduces semantic tags (`<header>`, `<nav>`, `<article>`, `<footer>`) for cleaner structure and SEO.
- Adds `<canvas>` / SVG drawing, local storage (`localStorage`), geolocation, and better mobile/form input types (`email`, `date`).

---

### Q4. Explain the Three-Tier Architecture of a Web Application with a diagram and advantages.
A **Web Application** is an interactive software program accessed through a browser rather than installed on a PC.

```text
[ 1. Presentation Tier ] ──► Browser UI (HTML, CSS, JS)
           ▲ │
           │ ▼  (HTTP / REST API)
[ 2. Application Tier ]  ──► Server Logic (PHP, Node.js, Java, Python)
           ▲ │
           │ ▼  (SQL / DB Driver)
[ 3. Database Tier ]     ──► Data Storage (PostgreSQL, MySQL, Oracle)
```

- **Presentation Layer:** Shows the user interface and collects user input.
- **Application (Logic) Layer:** Processes business rules, security checks, and calculations.
- **Database Layer:** Stores and retrieves persistent data safely.

**Advantages:** Easy to maintain/update each layer separately, better security (browser never talks directly to the database), and independent scaling of servers.

---

### Q5. What is an API? Explain RESTful APIs, HTTP methods, status codes, JSON, and REST vs SOAP.
An **API (Application Programming Interface)** is a set of rules allowing two software programs to talk to each other. A **RESTful API** uses standard HTTP URLs and stateless requests to exchange data cleanly.

**Main HTTP Methods:**
- `GET`: Read/fetch data (e.g., get account balance).
- `POST`: Create new data (e.g., submit a payment).
- `PUT`: Replace/update an entire record.
- `PATCH`: Partially update a record.
- `DELETE`: Remove a record.

**Common HTTP Status Codes:** `200 OK` (Success), `201 Created`, `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found`, `500 Internal Server Error`.  
**JSON:** Lightweight, human-readable text format (`{"name": "Rahim", "balance": 5000}`) used to pass API data.

**REST vs SOAP:**
- **REST:** Uses HTTP + lightweight **JSON** (or XML), fast, easy, ideal for web and mobile apps.
- **SOAP:** Strict protocol using heavy **XML** envelopes and built-in WS-Security; slower, used mostly in legacy enterprise/banking integrations.

---

## B. Web Application Security

### Q6. What is Cross-Site Scripting (XSS)? Explain its 3 types and prevention.
**XSS** occurs when an attacker injects malicious JavaScript into a trusted website so it runs inside other users' browsers (stealing session cookies or redirecting users).

1. **Stored XSS:** The malicious script is saved permanently in the website's database (e.g., in a comment box) and runs whenever anyone views that page.
2. **Reflected XSS:** The malicious script is placed inside a URL link and immediately bounced back by the server when a victim clicks that link.
3. **DOM-Based XSS:** The attack happens entirely in the browser's client-side JavaScript without touching the server, by unsafely writing URL data into the page DOM.

**Preventive Measures:** Output encoding/escaping (`<` to `&lt;`), strict input validation, using safe frameworks, setting `HttpOnly` on session cookies, and enabling **Content Security Policy (CSP)**.

---

### Q7. What is SQL Injection? Explain how it occurs and how to prevent it.
**SQL Injection (SQLi)** happens when untrusted user input is joined directly into a database SQL query, letting attackers run their own SQL commands (e.g., typing `' OR '1'='1` in a login box to bypass passwords or steal tables).

**Preventive Techniques:**
1. **Parameterized Queries / Prepared Statements:** Separate SQL command code from user data so input is always treated strictly as plain text, never as SQL code.
2. **Input Validation:** Check data types, lengths, and allowed formats (Whitelisting) before processing.
3. **Least Privilege:** Give the web app's database account only minimal permissions (never superuser/admin rights).

---

### Q8. What is CSRF? Explain how it works and how to prevent it.
**CSRF (Cross-Site Request Forgery)** tricks a logged-in user's browser into sending an unwanted action (like transferring money or changing a password) to a trusted bank website without the user knowing—because the browser automatically sends the user's active session cookie with the request.

**Preventive Mechanisms:**
1. **Anti-CSRF Tokens:** Include a unique, secret random token in every sensitive form/request that the attacker's fake site cannot guess.
2. **SameSite Cookies:** Set session cookies with `SameSite=Strict` or `SameSite=Lax` so browsers do not send cookies on cross-site requests.
3. **Re-Authentication:** Ask for PIN/OTP/password again before critical actions like fund transfers.

---

### Q9. Explain Authentication and Session Management in web applications.
- **Session Hijacking:** An attacker steals a valid session ID (via XSS or unencrypted network) and impersonates the user.
- **Session Fixation:** An attacker forces a victim to log in using a session ID already known to the attacker.
- **Cookie Security:** Always mark session cookies with `Secure` (HTTPS only), `HttpOnly` (hidden from JavaScript), and `SameSite` flags, and regenerate the session ID after login.
- **Password Hashing:** Never store plain passwords; hash them with slow, salted algorithms like **bcrypt** or **Argon2**.
- **MFA (Multi-Factor Authentication):** Require a second proof (OTP, Authenticator app, biometrics) along with the password.

---

## C. Cybersecurity Fundamentals

### Q10. What is Cybersecurity? Explain major types of cyberattacks.
**Cybersecurity** is the practice of defending computers, servers, networks, and apps from digital attacks:
1. **Phishing:** Fake emails/SMS/sites tricking users into revealing passwords or OTPs.
2. **Ransomware:** Malware that encrypts files and demands ransom payment.
3. **Malware:** Harmful software (viruses, worms, trojans, spyware) that steals data or damages systems.
4. **DoS (Denial of Service):** One machine floods a server with junk traffic so real users cannot access it.
5. **DDoS (Distributed DoS):** Thousands of infected computers (*botnet*) attack a server simultaneously to crash it.
6. **Man-in-the-Middle (MITM):** An attacker secretly intercepts or alters communication between user and server.
7. **Social Engineering:** Manipulating people psychologically to break security rules or reveal secrets.

---

### Q11. What is the OWASP Top 10? Discuss any five major vulnerabilities.
**OWASP Top 10** is a globally trusted list published by the Open Web Application Security Project highlighting the **10 most critical web application security risks**, helping developers build safer software.

**Five Major Vulnerabilities:**
1. **Broken Access Control:** Users can access pages, files, or other people's accounts they shouldn't see.
2. **Cryptographic Failures:** Weak or missing encryption exposing passwords, card numbers, or personal data.
3. **Injection (SQLi, Command Injection):** Untrusted user input executed as code/commands.
4. **Insecure Design:** Missing security planning right from the software architecture stage.
5. **Security Misconfiguration:** Leaving default passwords, open cloud buckets, or detailed error messages turned on.

---

### Q12. Differentiate between Vulnerability Assessment and Penetration Testing (VAPT) and explain Pen-Testing phases.
- **Vulnerability Assessment (VA):** Broadly scans systems (mostly using automated tools) to **list and rank all known weaknesses**—without exploiting them.
- **Penetration Testing (PT):** Security experts act like real ethical hackers and **actively try to exploit weaknesses** to see how deep an attacker could break in.

**Major Phases of Penetration Testing:**
1. **Planning & Reconnaissance:** Define scope and gather target info.
2. **Scanning:** Find open ports, services, and vulnerabilities.
3. **Gaining Access (Exploitation):** Test exploiting flaws (like SQLi or weak auth).
4. **Maintaining Access / Privilege Escalation:** Check how much sensitive data can be reached.
5. **Reporting & Remediation:** Write a clear report with fixes, then re-test after fixing.

---

## D. Practical and Analytical Questions

### Q13. What is a Web Application Firewall (WAF)? Differentiate WAF vs Network Firewall.
A **WAF (Web Application Firewall)** inspects **HTTP/HTTPS traffic** (Layer 7) going to and from a web app to block application-level attacks like SQL Injection, XSS, CSRF, and malicious bots before they reach the server code.

| Feature | Network Firewall | Web Application Firewall (WAF) |
|---|---|---|
| **OSI Layer** | Layers 3 & 4 (Network / Transport) | **Layer 7 (Application — HTTP/HTTPS)** |
| **What It Checks** | IP addresses, ports, TCP/UDP packets | URLs, HTTP headers, JSON/form inputs, cookies |
| **Protects Against** | Unauthorized port access, network scans | **SQL Injection, XSS, DDoS floods, OWASP Top 10** |

---

### Q14. Design a security plan for a Government Online Portal storing sensitive personal & financial data.
1. **HTTPS and TLS Implementation:** Force **HTTPS (TLS 1.3)** site-wide with HSTS enabled and valid CA certificates.
2. **Secure Authentication and Authorization:** Require strong passwords, mandatory **MFA** (OTP/Authenticator), and strict **RBAC** + Least Privilege on every backend route.
3. **Password Hashing and Session Management:** Hash passwords with **bcrypt/Argon2 + salt**; issue random, `HttpOnly`, `Secure`, `SameSite` session tokens with idle timeouts.
4. **SQL Injection and XSS Prevention:** Use **parameterized queries** everywhere for DB calls and enable **Content Security Policy (CSP)** against XSS.
5. **CSRF Protection:** Attach unique anti-CSRF tokens to all state-changing forms/APIs.
6. **Input Validation and Output Encoding:** Validate every input on the server (whitelisting) and encode outputs before showing them in HTML.
7. **Database Encryption and Access Control:** Encrypt sensitive fields (NID, bank details) at rest (`AES-256`), restrict DB network access to app servers only, and take encrypted backups.
8. **Security Logging, Monitoring, and Regular VAPT:** Feed all web/WAF/DB logs into a 24/7 **SIEM**, perform regular automated scans, and run independent **VAPT** audits before major releases.

---

### Q15. What is a DDoS attack? Discuss its impact and prevention/mitigation techniques.
A **DDoS (Distributed Denial of Service)** attack uses thousands of compromised devices (*botnets*) to flood a web server or network with massive fake traffic, exhausting CPU, RAM, or bandwidth so real users cannot open the site.

**Prevention and Mitigation Techniques:**
1. **Traffic Filtering & WAF:** Inspect incoming requests and drop malformed or bot-like traffic automatically.
2. **Rate Limiting:** Limit how many requests one IP address can make per second (blocks brute-force and HTTP floods).
3. **CDN (Content Delivery Network):** Cache static pages globally and absorb traffic spikes across edge servers worldwide (e.g., Cloudflare).
4. **DDoS Protection Services & Anycast Routing:** Route incoming traffic through cloud scrubbing centres that filter out bad packets and send only clean traffic to the bank's origin server.
5. **Redundancy & Auto-Scaling:** Keep extra server capacity and redundant ISP links ready to handle sudden traffic surges.
