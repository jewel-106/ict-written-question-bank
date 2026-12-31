# Chapter 07: Secure Programming

> **Exam Style:** Simple, clear, and easy-to-remember points for Bangladesh Bank AD (ICT) Written Exam.

---

## A. Secure Programming Fundamentals

### Q1. What is Secure Programming? Explain its fundamental principles.
**Secure Programming** is writing software code in a way that protects it from bugs, crashes, and cyberattacks right from the design and coding stage.

**Fundamental Principles:**
1. **Confidentiality:** Ensure sensitive data (passwords, keys, balances) is never leaked in logs, errors, or plain text.
2. **Integrity:** Ensure code and data cannot be tampered with by unauthorized inputs.
3. **Availability:** Write efficient code with rate limits and error handling so attackers cannot crash the app.
4. **Least Privilege:** Run code and database connections with only the minimum permissions needed.
5. **Defense in Depth:** Use multiple layers of protection (input check + parameterized SQL + WAF + encryption) so if one fails, others still protect the system.
6. **Fail-Safe Defaults:** If an auth check or error fails, default to **denying access** rather than letting the user in.

---

### Q2. What is SSDLC? Explain how security fits into each stage.
**SSDLC (Secure Software Development Life Cycle)** integrates security practices into every phase of building software—instead of checking security only at the very end.

1. **Security Requirements:** Define privacy, compliance, authentication, and data protection goals before coding starts.
2. **Threat Modeling (Design):** Identify possible attack paths early and design defenses into the architecture.
3. **Secure Coding (Implementation):** Follow coding standards (no hardcoded secrets, use prepared statements, validate inputs) and run peer code reviews.
4. **Security Testing:** Run automated and manual tests (**SAST, DAST, VAPT**) before release to catch flaws early.
5. **Secure Deployment & Maintenance:** Harden servers, apply TLS/firewalls, monitor logs, and patch vulnerabilities promptly.

---

### Q3. What is Threat Modeling? Explain the STRIDE methodology with examples.
**Threat Modeling** is a structured way to think like an attacker during the **software design phase** to spot weak points and add protections before writing a single line of code (saving huge fix costs later).

**STRIDE Methodology:**

| Letter | Threat | Meaning | Banking Example |
|---|---|---|---|
| **S** | **Spoofing** | Pretending to be someone else | Attacker logs in using a stolen OTP/session |
| **T** | **Tampering** | Changing data maliciously | Changing transfer amount from `500` to `50000` in request |
| **R** | **Repudiation** | Denying doing an action | Customer denies making a transfer due to missing audit logs |
| **I** | **Information Disclosure** | Leaking private data | Detailed error message reveals database table names |
| **D** | **Denial of Service** | Crashing or slowing down service | Flooding login API with millions of requests |
| **E** | **Elevation of Privilege** | Gaining higher admin rights | Normal user edits URL/role to access Admin Dashboard |

---

### Q4. Explain Input Validation and Output Encoding. Differentiate Whitelisting vs Blacklisting.
- **Input Validation:** Checking all user input on the **server side** (type, length, format, range) before using it—prevents SQL Injection, Command Injection, and Buffer Overflows.
- **Output Encoding:** Safely converting special characters (like `<`, `>`, `"`, `'`) before showing data on a webpage—prevents **XSS** attacks.

**Whitelisting vs Blacklisting:**
- **Whitelisting (Allowlist — Recommended):** Define **only what is strictly allowed** and reject everything else (e.g., an OTP must contain *only* 6 digits `0–9`). Very secure.
- **Blacklisting (Denylist):** Try to list and block known "bad" words/characters (e.g., blocking `<script>`). Weak, because attackers find clever tricks to bypass it.

**Common Input Validation Vulnerabilities:** SQL Injection, Cross-Site Scripting (XSS), Path Traversal (`../../etc/passwd`), and Buffer Overflow.

---

## B. Common Programming Vulnerabilities

### Q5. What is Buffer Overflow? Explain how it occurs in C/C++ and preventive mechanisms.
**Buffer Overflow** happens when a program writes **more data into a fixed-size memory buffer than it can hold**, causing extra data to spill over and overwrite nearby memory (even altering program control flow to run attacker code).

**Why Common in C/C++:** C/C++ let developers manage raw memory directly and have unsafe functions like `strcpy()` and `gets()` that do not check input length automatically.

**Preventive Mechanisms:**
1. **Bounds Checking:** Always check input length and use safe functions (`strncpy()`, `snprintf()`, or `fgets()`).
2. **Stack Canaries:** The compiler places a secret random value (*canary*) before the return address on the stack; if an overflow overwrites it, the program stops immediately.
3. **ASLR (Address Space Layout Randomization):** Randomly moves memory locations (stack, heap, libraries) every time the program runs so attackers cannot guess where to jump.

---

### Q6. Explain Injection Attacks (SQL, Command, LDAP) and how to prevent them.
Injection attacks occur when untrusted user input is treated as executable code by an interpreter:
1. **SQL Injection:** Injecting SQL (`' OR 1=1 --`) into a query to bypass login or steal tables.
2. **Command Injection:** Injecting OS shell commands (`127.0.0.1; rm -rf /`) into an app that calls system commands.
3. **LDAP Injection:** Injecting special filter characters (`*`, `)(`) into directory login queries to bypass authentication.

**Prevention:** Always use **Parameterized Queries / Prepared Statements** for SQL, avoid calling raw OS shell commands (use safe language APIs instead), escape/validate LDAP inputs, and apply strict server-side whitelisting.

---

### Q7. Explain XSS types and secure coding practices to prevent XSS.
- **Stored XSS:** Malicious JS saved in DB and shown to all visitors.
- **Reflected XSS:** Malicious JS sent via URL and bounced back right away.
- **DOM-Based XSS:** Vulnerable client-side JS reads untrusted URL data and writes it straight into HTML (`innerHTML`).

**Secure Coding Practices:**
1. Use context-aware **Output Encoding** (HTML, JS, URL encoding).
2. Use `textContent` instead of `innerHTML` in JavaScript.
3. Use modern templating/frameworks that auto-escape output.
4. Set a strict **Content Security Policy (CSP)** header and `HttpOnly` cookies.

---

### Q8. Explain Authentication and Authorization in secure programming.
- **Password Hashing & Salting:** Never save plain passwords. Add a unique random **salt** per user and hash with slow algorithms (**bcrypt, Argon2, PBKDF2**) so rainbow-table attacks fail.
- **MFA (Multi-Factor Authentication):** Combine password with OTP, Authenticator TOTP, or biometrics.
- **RBAC (Role-Based Access Control):** Check user roles (`isAdmin`, `isTeller`) on the **backend server** for every single API request—never trust hidden form fields or frontend checks alone.
- **Session Security:** Generate unpredictable random session tokens, transmit only over HTTPS, mark `HttpOnly` + `Secure` + `SameSite`, rotate token on login, and destroy on logout.

---

### Q9. What is Cryptographic Security in software development? Explain key management.
Good cryptographic coding protects secrets cleanly:
- **Symmetric Encryption (AES-256-GCM):** For encrypting stored DB fields, files, and backups quickly.
- **Asymmetric Encryption (RSA / ECC):** For secure key exchange and TLS handshakes.
- **Hashing (SHA-256, bcrypt/Argon2):** For password storage and file integrity checks.
- **Digital Signatures:** For verifying software updates, webhooks, and financial transactions.

**Importance of Secure Key Management:**  
Even the strongest encryption fails if keys are leaked. Never hardcode API keys or encryption keys in source code or Git! Store them in **environment variables, Hardware Security Modules (HSMs), or Cloud KMS/Vaults**, and rotate keys regularly.

---

## C. Secure Software Development and Testing

### Q10. Differentiate between SAST, DAST, and IAST.

| Feature | SAST (Static Testing) | DAST (Dynamic Testing) | IAST (Interactive Testing) |
|---|---|---|---|
| **How It Works** | Scans **source code** (White-Box) without running the app | Attacks the **running app** from outside (Black-Box) | Uses an agent **inside** the running app during testing (Gray-Box) |
| **When Used** | Early in coding / CI pipeline | Staging / QA environment | QA / Automated testing |
| **Finds** | Hardcoded keys, unsafe SQL/code patterns | Server config issues, live XSS/SQLi, auth bugs | Deep code + runtime flow flaws with high accuracy |

---

### Q11. What is Code Review? Explain Manual vs Automated Code Analysis.
**Code Review** is checking source code before deployment to catch logic errors, security holes, and bad practices early.
- **Manual Code Review:** Experienced developers read peer code line-by-line (great for catching business logic flaws, broken access control, and design bugs).
- **Automated Code Analysis:** Tools like SonarQube, Semgrep, or ESLint scan thousands of lines in seconds (great for catching known syntax bugs, injection risks, and leaked keys).  
*Best Practice:* Combine automated scanning on every commit with human peer review before merging.

---

### Q12. What is Software Supply Chain Security? Explain dependencies, scanning, and SBOM.
Modern apps rely heavily on open-source packages (`npm`, `pip`, `Maven`). **Software Supply Chain Security** protects the app from attacks hidden inside third-party tools, libraries, or build pipelines:
1. **Dependency Management:** Pin exact library versions and download only from trusted official registries.
2. **Third-Party Libraries & Updates:** Only use active, well-maintained libraries and update them quickly when security fixes arrive.
3. **Vulnerability Scanning (SCA):** Run automated tools (`npm audit`, Snyk, Dependabot) to flag vulnerable libraries.
4. **SBOM (Software Bill of Materials):** A complete, clear inventory list of every library and version inside your software—so if a new flaw (like Log4j) appears, you know instantly whether your app is affected.

---

## D. Practical and Analytical Questions

### Q13. Explain OWASP Secure Coding Practices (8 key principles).
1. **Input Validation:** Validate all inputs on the server using strict whitelisting.
2. **Output Encoding:** Encode outputs before rendering in browsers to block XSS.
3. **Authentication & Password Management:** Enforce MFA, strong password policies, and salted bcrypt/Argon2 hashing.
4. **Session Management:** Use short-lived, `HttpOnly`, `Secure`, `SameSite` tokens and regenerate on login.
5. **Access Control:** Enforce deny-by-default and verify user permissions on every server endpoint.
6. **Cryptographic Practices:** Use proven standards (AES-256, TLS 1.3), never custom crypto, and keep keys out of source code.
7. **Error Handling & Logging:** Show generic friendly messages to users (never stack traces), while logging detailed security events safely.
8. **Database Security:** Use parameterized queries/prepared statements everywhere and Least Privilege DB accounts.

---

### Q14. Design a secure online banking money-transfer web application.
1. **User Authentication & Authorization:** Require strong passwords + **MFA (OTP/TOTP)** on login and transfer; verify on the server that the logged-in user owns the source account.
2. **Input Validation & Output Encoding:** Validate account numbers, positive transfer amounts (`amount > 0`), and remarks on the server; encode outputs to prevent XSS.
3. **SQL Injection Prevention:** Use **parameterized queries / prepared statements** for all balance checks and transfer updates.
4. **Secure Session Management:** Issue random `HttpOnly`, `Secure`, `SameSite=Strict` tokens with short idle expiry and logout invalidation.
5. **Encryption of Sensitive Information:** Use **TLS 1.3** for all network traffic and **AES-256** encryption for stored account/NID data and backups.
6. **Transaction Integrity and Validation:** Wrap debit + credit inside an atomic SQL **ACID transaction** with row locking (so double-clicks cannot transfer twice — use an **idempotency key**), verify balance on server, and confirm with OTP/PIN.
7. **Protection Against CSRF and XSS:** Require anti-CSRF tokens on every transfer form/API and set a strict **CSP header**.
8. **Security Logging and Audit Trails:** Log every login, failed attempt, and transfer (with user ID, timestamp, IP, amount) into immutable logs sent to a **SIEM**.

---

### Q15. What is a Zero-Day Vulnerability? How can teams reduce unknown software risks?
A **Zero-Day Vulnerability** is a newly discovered security flaw that the software vendor does not know about yet—so **no patch exists** ("zero days" to fix it) while attackers may already be exploiting it.

**How Developers & Security Teams Reduce Risks:**
1. **Patch Management:** Apply OS, library, and framework updates rapidly once patches drop, and use virtual patching (WAF rules) immediately if a zero-day is announced.
2. **Vulnerability Disclosure Policy:** Provide a clear, safe channel (or bug bounty) for ethical researchers to report flaws privately before hackers find them.
3. **Secure Updates:** Deliver software updates digitally signed so attackers cannot inject fake patches.
4. **Defense in Depth & Continuous Monitoring:** Use Least Privilege, network micro-segmentation, WAF, and 24/7 SIEM/EDR anomaly monitoring so even an unknown exploit gets spotted and stopped quickly.
