# Chapter 16: Data Security

> **Exam Style:** Simple, clear, and easy-to-remember points for Bangladesh Bank AD (ICT) Written Exam.

---

## A. Fundamental Concepts

### Q1. What is Data Security? Explain the CIA Triad with examples. Why is it important for financial institutions?
**Definition:**  
**Data Security** is the practice of protecting digital data from unauthorized access, theft, corruption, or loss throughout its entire lifecycle.

**The CIA Triad:**
1. **Confidentiality:** Ensuring sensitive data is seen **only by authorized people**.  
   *Example:* Encrypting a customer's bank PIN and account balance so hackers cannot read them.
2. **Integrity:** Ensuring data remains **accurate, complete, and unchanged** unless modified by an authorized person.  
   *Example:* Ensuring a Tk 5,000 money transfer cannot be secretly altered to Tk 50,000 during transmission.
3. **Availability:** Ensuring data and systems are **accessible and working** whenever authorized users need them.  
   *Example:* Keeping ATM and mobile banking servers online 24/7 with backups and DDoS protection.

**Importance for Financial Institutions:**
- Protects customer money and personal records from fraud and theft.
- Maintains public trust and bank reputation.
- Prevents financial losses from cyberattacks and system downtime.
- Meets central bank laws and compliance rules (like Bangladesh Bank ICT Guidelines and PCI DSS).

---

### Q2. Differentiate between Data Security, Information Security, and Cybersecurity.

| Feature | Data Security | Information Security (InfoSec) | Cybersecurity |
|---|---|---|---|
| **Main Focus** | Protecting raw digital data (files, databases, records) | Protecting **all forms** of information (digital + paper + spoken) | Protecting **digital systems, networks, and devices** from cyberattacks |
| **Objective** | Prevent unauthorized access, leak, or damage to stored/moving data | Ensure CIA (Confidentiality, Integrity, Availability) of business information | Defend internet-connected networks, apps, and servers from hackers |
| **Scope** | Narrowest (part of InfoSec) | Broadest (covers digital + physical documents) | Digital/online environment only |
| **Areas of Application** | Database encryption, masking, backups, DLP | Security policies, physical document locks, employee rules | Firewalls, antivirus, SIEM, phishing defense, penetration testing |

---

### Q3. What are security threats and vulnerabilities? Explain common attack types.
- **Vulnerability:** A weakness or gap in a system (e.g., unpatched software, weak password) that an attacker can exploit.
- **Threat:** Any potential danger or actor (e.g., hacker, malware, insider) that can take advantage of a vulnerability to cause harm.

**Major Attack Types:**
1. **Malware:** Harmful software (viruses, worms, trojans, spyware) designed to damage systems, steal data, or spy on users.
2. **Ransomware:** A type of malware that locks/encrypts a victim's files and demands money (ransom) to unlock them.
3. **Phishing:** Fake emails, SMS, or websites pretending to be trusted institutions (like a bank) to trick users into sharing passwords, OTPs, or card numbers.
4. **SQL Injection:** Typing malicious SQL code into a website's input box (like a login form) to trick the database into leaking or deleting data.
5. **Insider Threats:** Security risks coming from employees, contractors, or partners who misuse their authorized access intentionally or by mistake.
6. **Social Engineering:** Tricking people psychologically (over phone, email, or in person) into breaking security rules or revealing confidential information.

---

### Q4. Differentiate between Authentication, Authorization, and Accounting (AAA).
**AAA** is a security framework that controls who can enter a system, what they can do, and tracks what they did:

1. **Authentication ("Who are you?"):** Verifies the user's identity before granting access.  
   *Examples:* Username + password, OTP, fingerprint, NID check.
2. **Authorization ("What are you allowed to do?"):** Checks the user's permissions and roles after login.  
   *Examples:* A bank teller can view customer balances, while only a branch manager can approve large loans.
3. **Accounting / Auditing ("What did you do?"):** Logs and tracks every user action (login time, files viewed, transactions made) for monitoring and investigation.

**How AAA Protects Sensitive Data:**  
Authentication keeps strangers out, Authorization limits damage even if an account is compromised, and Accounting provides an audit trail to detect fraud or misuse quickly.

---

## B. Cryptography and Data Protection

### Q5. What is Cryptography? Explain Symmetric vs Asymmetric Encryption and differentiate between AES and RSA.
**Cryptography** is the science of converting readable data (*plaintext*) into unreadable text (*ciphertext*) using mathematical algorithms so only authorized people can read it.

1. **Symmetric Key Encryption:** Uses **one single secret key** for both encryption and decryption. It is very fast and used for large files and databases. *(Examples: AES, DES, 3DES)*
2. **Asymmetric Key Encryption:** Uses a **pair of keys**—a **Public Key** (shared openly to encrypt) and a **Private Key** (kept secret to decrypt). It is slower but solves the key-sharing problem. *(Examples: RSA, ECC)*

**AES vs RSA:**

| Feature | AES (Advanced Encryption Standard) | RSA (Rivest–Shamir–Adleman) |
|---|---|---|
| **Type** | Symmetric encryption (1 shared key) | Asymmetric encryption (Public + Private key) |
| **Key Size** | 128, 192, or 256 bits | 1024, 2048, or 4096 bits |
| **Speed** | Very fast; low CPU usage | Much slower; high CPU usage |
| **Main Use** | Encrypting databases, files, Wi-Fi, and bulk data | Exchanging keys securely, digital signatures, SSL/TLS handshake |

---

### Q6. What is a Cryptographic Hash Function? Explain its properties, applications, and differences from encryption and encoding.
**Definition:**  
A **Cryptographic Hash Function** is a one-way mathematical algorithm that turns input data of any size into a fixed-length random-looking string (called a *hash* or *digest*, e.g., SHA-256).

**Key Properties:**
1. **Deterministic:** Same input always gives the exact same hash.
2. **One-Way (Pre-image Resistant):** You cannot reverse a hash back into the original data.
3. **Avalanche Effect:** Changing even one letter changes the entire hash completely.
4. **Collision Resistant:** Two different inputs should almost never produce the same hash.

**Applications:** Storing passwords safely, checking file integrity (checksums), digital signatures, and blockchain.

**Differences:**

| Feature | Hashing | Encryption | Encoding |
|---|---|---|---|
| **Purpose** | Verify integrity & store passwords | Keep data secret (confidentiality) | Convert data format so systems can read/send it safely |
| **Reversible?** | No (One-way) | Yes (with the decryption key) | Yes (easily decoded by anyone) |
| **Key Used?** | No key | Yes (Secret or Public/Private key) | No key |
| **Example** | SHA-256, bcrypt | AES, RSA | Base64, URL encoding, ASCII |

---

### Q7. What is a Digital Signature? How does it work and ensure authentication, integrity, and non-repudiation?
**Definition:**  
A **Digital Signature** is a mathematical stamp attached to a digital message or document that proves who sent it and confirms it was not changed.

**How It Works (Using Public Key Cryptography):**
1. **Signing (Sender):** The sender passes the message through a hash function (e.g., SHA-256) to get a hash, then encrypts that hash using their **Private Key** to create the digital signature.
2. **Verifying (Receiver):** The receiver decrypts the signature using the sender's **Public Key** to get the original hash, hashes the received message themselves, and compares the two hashes. If they match, the message is valid.

**Security Guarantees:**
- **Authentication:** Only the owner of the private key could have created the signature.
- **Integrity:** Even a 1-bit change in the document causes the hash check to fail.
- **Non-Repudiation:** Because only the sender holds the private key, they cannot later deny signing or sending the document.

---

### Q8. What is Public Key Infrastructure (PKI)? Explain the roles of CA, certificates, and keys.
**Definition:**  
**PKI (Public Key Infrastructure)** is the complete system of hardware, software, policies, and standards needed to create, distribute, verify, and revoke digital certificates so people and websites can trust each other online.

**Key Roles:**
1. **Certificate Authority (CA):** A trusted organization (e.g., DigiCert, Let's Encrypt) that verifies an identity (like a bank's domain) and issues signed digital certificates.
2. **Digital Certificate:** An electronic ID card (X.509) issued by a CA that links an owner's name/domain to their Public Key, along with an expiry date.
3. **Public Key:** Shared inside the digital certificate; used by browsers/users to verify signatures or encrypt session keys.
4. **Private Key:** Kept strictly secret by the owner; used to decrypt messages and create digital signatures.

---

### Q9. Explain Data Encryption at Rest and in Transit. Discuss SSL/TLS, disk encryption, and database encryption.
1. **Data Encryption at Rest:** Protecting **stored data** on hard drives, SSDs, USBs, servers, or backups so thieves cannot read files even if they steal a physical disk.
   - *Disk Encryption:* Encrypts the entire storage drive or partition (e.g., BitLocker, LUKS).
   - *Database Encryption:* Encrypts database tables, columns (like NID or card numbers), and backups (e.g., Transparent Data Encryption / TDE).
2. **Data Encryption in Transit:** Protecting **moving data** while it travels across the internet or internal networks between a user and a server.
   - *SSL/TLS (HTTPS):* Creates a secure, encrypted tunnel between the user's browser/app and the bank's web server so hackers on public Wi-Fi or networks cannot intercept passwords or transaction details.

---

## C. Database and Access Security

### Q10. What is RBAC? Differentiate between RBAC, MAC, and DAC. Explain Least Privilege.
**RBAC (Role-Based Access Control):**  
RBAC assigns permissions to **job roles** (e.g., Teller, Manager, Auditor) rather than individual users. Users get only the permissions of the role assigned to them.

**Comparison of Access Control Models:**

| Feature | RBAC (Role-Based) | MAC (Mandatory) | DAC (Discretionary) |
|---|---|---|---|
| **Who Controls Access?** | System Admins via organizational roles | Central strict policy & security labels (Top Secret, Confidential) | The data/file owner |
| **Flexibility** | Easy to manage in large companies | Very strict; users cannot change permissions | Very flexible; owners can share files freely |
| **Where Used** | Banks, hospitals, corporate IT | Military, intelligence, government | Personal computers, shared office folders |

**Principle of Least Privilege:**  
Every user, program, or system should be given **only the minimum access** needed to do their job—and nothing more. This limits damage if an account is hacked or misused.

---

### Q11. Discuss major database security threats and protection mechanisms.
**Major Threats:** SQL Injection, weak/default passwords, excessive user privileges, unencrypted backups, insider misuse, and unpatched database software.

**Protection Mechanisms:**
1. **SQL Injection Prevention:** Use **parameterized queries (prepared statements)** and strict input validation so user input is never executed as SQL commands.
2. **Database Auditing:** Record all logins, schema changes, and sensitive queries to detect suspicious behavior early.
3. **Access Control:** Apply RBAC, Principle of Least Privilege, and disable unused accounts or remote root login.
4. **Encryption:** Encrypt sensitive columns (passwords, card data), entire databases (at rest), and database connections (TLS in transit).
5. **Database Backup:** Take regular automated, encrypted off-site backups and test restores regularly to recover from ransomware or crashes.

---

### Q12. What is Data Loss Prevention (DLP)? How does it work?
**Definition:**  
**DLP (Data Loss Prevention)** is a set of security tools and rules that prevents sensitive data (like customer lists, NIDs, or card numbers) from leaving an organization without permission.

**How DLP Works:**
1. **Identify:** Scans endpoints, networks, and cloud storage to locate sensitive data using patterns (like 16-digit card numbers or NID formats) and labels.
2. **Monitor:** Watches data *in use* (copy-paste, printing, USB drives), *in motion* (emails, file uploads), and *at rest* (servers, laptops).
3. **Prevent:** Automatically blocks unauthorized transfers (e.g., stops an employee from emailing a customer Excel sheet to a personal Gmail or copying it to a USB stick) and alerts security admins.

---

## D. Advanced Security and Practical Applications

### Q13. What is Zero Trust Security Architecture? How does it differ from traditional perimeter security?
**Definition:**  
**Zero Trust** is a modern security model built on the rule: **"Never trust, always verify."** No user or device is trusted automatically—even if it is already inside the company's office network.

**Fundamental Principles:**
1. **Verify Explicitly:** Always authenticate and authorize based on user identity, device health, location, and behavior.
2. **Least Privilege Access:** Give minimal, just-in-time access only for the needed task.
3. **Assume Breach:** Design networks in small isolated segments (*micro-segmentation*) and encrypt everything assuming an attacker might already be inside.

**Difference from Traditional Perimeter Security:**
- *Traditional ("Castle-and-Moat"):* Focuses on a strong outer firewall; once a user/hacker gets inside the network (via VPN or phishing), they can move freely inside.
- *Zero Trust:* Removes the "trusted internal network" idea and checks every single request, user, and device at every step.

---

### Q14. What is a SIEM system? Explain its functions.
**Definition:**  
**SIEM (Security Information and Event Management)** is a centralized security platform that collects, analyzes, and correlates log data from across an entire IT network in real time to spot cyberattacks.

**How SIEM Helps:**
1. **Log Collection:** Gathers logs from firewalls, servers, databases, routers, antivirus, and apps into one central place.
2. **Security Monitoring:** Watches network and user activity 24/7 on a live dashboard.
3. **Threat Detection:** Uses rules and AI to connect small clues (e.g., 20 failed logins + a large database export at 2 AM) and raise instant alerts.
4. **Incident Response:** Helps security teams investigate the attack timeline quickly, block the threat, and produce compliance audit reports.

---

### Q15. A commercial bank suffered unauthorized database access and customer data leakage. Explain your response plan.
1. **Identify the Source and Nature of the Breach:**
   - Check SIEM alerts, database logs, and web firewall logs to find *how* the attacker entered (e.g., stolen credentials, SQL injection, or unpatched server) and *what* customer tables were accessed.
2. **Contain the Security Incident:**
   - Isolate affected servers from the network (without turning them off, to keep memory evidence), disable compromised user accounts, revoke active sessions/tokens, and block attacker IP addresses.
3. **Investigate System Logs and Preserve Evidence:**
   - Copy and lock read-only forensic images of disk, memory, database audit logs, and network traffic with timestamps and hashes so evidence is intact for legal/regulatory investigation (e.g., Bangladesh Bank / BFIU reporting).
4. **Protect Customer Information Through Encryption:**
   - Enable strong encryption at rest (AES-256 / TDE) for databases and backups, column-level encryption/masking for sensitive fields (NID, card/PIN), and TLS 1.3 for all data in transit. Rotate all exposed encryption keys and passwords.
5. **Strengthen Authentication and Access Control:**
   - Enforce mandatory Multi-Factor Authentication (MFA) for all staff and DB admins, apply RBAC and Least Privilege, adopt Zero Trust checks, and remove shared or unused admin accounts.
6. **Implement Database Security and Monitoring:**
   - Fix code vulnerabilities (use prepared statements against SQL injection), deploy a Database Activity Monitoring (DAM) tool, configure DLP, and feed all DB logs into a 24/7 SIEM.
7. **Develop an Incident Response and Disaster Recovery Plan:**
   - Update the formal Incident Response Plan (IRP) with clear team roles, notify affected customers and regulators as required by law, restore clean verified backups if needed, and conduct regular VAPT audits and staff phishing drills.
