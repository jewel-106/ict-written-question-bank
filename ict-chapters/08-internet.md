# Chapter 08: Internet

> **Exam Style:** Simple, clear, and easy-to-remember points for Bangladesh Bank AD (ICT) Written Exam.

---

## A. Internet Fundamentals

### Q1. What is the Internet? Explain its history, architecture, and Internet vs Intranet vs Extranet.
**Definition:**  
The **Internet** is a global "network of networks" connecting millions of private, public, academic, business, and government computers worldwide using the standard **TCP/IP** protocol suite.

- **History:** Started in 1969 as **ARPANET** (US Defense project) → adopted TCP/IP in 1983 → expanded globally after Tim Berners-Lee invented the World Wide Web (WWW) in 1989–1991.
- **Architecture:** Hierarchical structure made of Tier-1/Tier-2/Tier-3 ISPs, undersea fiber-optic backbones, Internet Exchange Points (IXPs), routers, and end-user devices.

**Internet vs Intranet vs Extranet:**

| Feature | Internet | Intranet | Extranet |
|---|---|---|---|
| **Who Can Access** | Anyone in the public worldwide | Only employees **inside** one organization | Employees + **selected external partners** (vendors, clients) |
| **Network Type** | Public network | Private internal network | Private network with controlled external VPN/login access |
| **Example** | Google, public bank website | Internal bank HR/circular portal | Supplier portal connecting a bank to card vendors |

---

### Q2. Explain how the Internet works and the roles of its key parts.
When you visit a website or send a message:
1. **Modem:** Converts digital data from your device/router into signals that travel over ISP fiber/cable/telephone lines (and vice versa).
2. **Router:** Connects your home/office LAN to your ISP and forwards data packets along the best path.
3. **ISP (Internet Service Provider):** Company (e.g., BTCL, Grameenphone, local fiber ISPs) that provides internet access and assigns your Public IP.
4. **IP Address:** Unique address identifying the sender and destination servers.
5. **DNS:** Converts the website name (e.g., `bb.org.bd`) into its IP address.
6. **TCP/IP:** Breaks the message into numbered packets, routes them over the network, and reassembles them accurately at the destination.
7. **Internet Backbone:** High-capacity fiber-optic submarine cables and core routers connecting countries and continents at ultra-high speed.

---

### Q3. What is the World Wide Web (WWW)? Differentiate Internet vs WWW.
- **The Internet** is the **physical hardware network** (cables, routers, servers, satellites) that carries data globally.
- **The WWW (Web)** is **one service running on top of the Internet**—a collection of linked web pages and multimedia documents accessed via HTTP/HTTPS. *(Other Internet services include Email, FTP, VoIP, and SSH.)*

**Key Roles:**
- **Web Browser:** Client app that requests and displays web pages.
- **Web Server:** Server hosting web files/apps and replying to browser requests.
- **Hypertext:** Text containing clickable links to other information.
- **Hyperlinks:** Clickable connections (`<a>` links) that jump from one web page or resource to another.

---

### Q4. Explain IPv4 and IPv6 addressing systems (structures, address space, pros/cons).

| Feature | IPv4 | IPv6 |
|---|---|---|
| **Size & Structure** | **32-bit**, 4 decimal octets (`192.168.1.1`) | **128-bit**, 8 hexadecimal groups (`2001:0db8:85a3::8a2e:0370:7334`) |
| **Address Space** | ~4.3 billion ($2^{32}$) | ~$3.4 \times 10^{38}$ ($2^{128}$) — virtually unlimited |
| **Advantages** | Simple, supported everywhere | Huge address space, built-in IPsec, faster routing, no NAT needed |
| **Limitations** | Address exhaustion; needs NAT | Harder to read; gradual transition alongside IPv4 |

---

### Q5. What is DNS? Explain its hierarchy, resolution process, and Domain Name vs URL vs IP Address.
**DNS (Domain Name System)** translates human-readable domain names into machine-readable IP addresses.

**Hierarchical Architecture:**
1. **Root Level (`.`):** Top of the tree (13 root server clusters worldwide).
2. **TLD (Top-Level Domain):** `.com`, `.org`, `.bd`, `.gov`.
3. **Second-Level / Domain:** `bb.org.bd`, `google.com` (managed by Authoritative Name Servers).

**Resolution Process:** Browser cache → ISP Recursive Resolver → Root Server → TLD Server → Authoritative Name Server → returns IP → Browser loads site.

**Domain Name vs URL vs IP Address:**
- **Domain Name:** Human name of a site (`www.bb.org.bd`).
- **URL:** Full address including protocol and path (`https://www.bb.org.bd/en/index.php`).
- **IP Address:** Numerical network address of the server (`103.112.x.x`).

---

## B. Internet Protocols and Services

### Q6. Explain HTTP, HTTPS, FTP, SFTP, SMTP, POP3, IMAP, and DNS with ports.

| Protocol | Main Function | Application | Default Port |
|---|---|---|---|
| **HTTP** | Transfers plain web pages | Normal non-sensitive websites | 80 |
| **HTTPS** | Transfers **encrypted** web pages (TLS) | Online banking, login, e-commerce | 443 |
| **FTP** | Transfers files (unencrypted) | Basic public file downloads/uploads | 20, 21 |
| **SFTP** | Secure File Transfer over SSH (encrypted) | Bank file batch uploads, server admin | 22 |
| **SMTP** | Sends outgoing emails | Sending mail between clients/servers | 25 / 587 |
| **POP3** | Downloads emails to one PC | Single-device offline email reading | 110 |
| **IMAP** | Syncs emails across devices on server | Reading mail on phone + laptop together | 143 |
| **DNS** | Resolves domain names to IP addresses | Opening any website | 53 |

---

### Q7. Explain how E-mail works and differentiate SMTP, POP3, and IMAP.
**Working Mechanism:**  
Sender writes mail → Email client sends it to Sender's Mail Server via **SMTP** → Sender's server looks up Receiver's domain (MX record via DNS) and sends mail to Receiver's Mail Server via **SMTP** → Receiver fetches/reads mail using **IMAP** or **POP3**.

**Differences:**
- **SMTP:** Used only for **sending/pushing** emails.
- **POP3:** **Downloads** emails to local device and usually removes them from the server (saves server space, doesn't sync folders).
- **IMAP:** **Keeps** emails on the server and syncs read/unread status and folders across all your phones and PCs.

---

### Q8. Explain IPv4 packet structure, packet forwarding, and roles of TCP & UDP.
**IPv4 Packet Structure:** Contains a **Header** (20–60 bytes: Version, Header Length, TTL, Protocol, Checksum, Source IP, Destination IP) + **Payload** (the actual data from TCP/UDP).  
**Packet Forwarding:** Each router reads the packet's **Destination IP**, looks up its routing table, decreases TTL (Time to Live) by 1, and forwards the packet to the next hop toward the destination.

**Roles of TCP and UDP:**
- **TCP:** Breaks large files into segments, ensures **100% reliable, ordered delivery** with acknowledgments and resends (used for banking, web, email).
- **UDP:** Sends small datagrams quickly without handshakes or resends—best where **speed matters more than perfection** (live video, VoIP, DNS).

---

### Q9. What is a Proxy Server? Explain Forward Proxy vs Reverse Proxy and their uses.
A **Proxy Server** sits between a client and a target server, forwarding requests and responses on their behalf.

- **Forward Proxy:** Sits in front of **users/clients** (e.g., an office network). When staff browse the web, requests go through the forward proxy first.  
  *Uses:* **Privacy** (hides client IP), **content filtering** (blocks unsafe sites at office), and caching.
- **Reverse Proxy:** Sits in front of **web servers** (like Nginx/Caddy/Cloudflare). Visitors connect to the reverse proxy, which forwards requests to backend app servers.  
  *Uses:* **Load balancing** across servers, **web server security** (hides backend IPs, terminates SSL/TLS, blocks DDoS).

---

## C. Internet Technologies and Applications

### Q10. What is Cloud-Based Internet Service? Discuss online storage, software delivery, and collaboration.
**Cloud-Based Internet Services** deliver storage, software, and computing over the internet rather than local hard drives:
1. **Online Storage:** Saving and syncing files securely online (e.g., Google Drive, OneDrive, S3/MinIO).
2. **Software Delivery (SaaS):** Running apps directly in a browser without installation (e.g., Gmail, Microsoft 365).
3. **Remote Collaboration:** Multiple staff editing documents, holding video meetings, and tracking tasks in real time from anywhere (e.g., Google Docs, Zoom, Teams).

**Advantages:** Access anywhere, automatic backups, lower IT cost, easy scaling.  
**Limitations:** Needs steady internet, ongoing subscription fees, data privacy/security concerns.

---

### Q11. Explain IoT and its applications in smart homes, healthcare, industries, and smart cities.
**IoT (Internet of Things)** connects physical objects with sensors and chips to the internet so they collect data and act automatically without constant human typing:
- **Smart Homes:** Smart locks, lights, security cameras, and ACs controlled via phone.
- **Healthcare:** Wearable heart-rate/glucose monitors alerting doctors in emergencies.
- **Industries:** Sensors predicting machine breakdowns before factories stop.
- **Smart Cities:** Smart traffic lights reducing jams, smart water/electric meters, and pollution sensors.

---

### Q12. What is E-Commerce? Explain its 4 major models and role of Internet technologies.
**E-Commerce (Electronic Commerce)** is buying and selling goods or services over the internet.

1. **B2B (Business-to-Business):** One company sells to another (e.g., wholesale supplier to retailer, Alibaba).
2. **B2C (Business-to-Consumer):** Company sells directly to end customers (e.g., Daraz, Chaldal, Amazon).
3. **C2C (Consumer-to-Consumer):** Individuals sell to other individuals via an online platform (e.g., Bikroy.com, Facebook Marketplace).
4. **C2B (Consumer-to-Business):** Individuals offer services/products to companies (e.g., freelancers on Upwork/Fiverr selling to businesses).

**Role of Internet Tech:** Provides global 24/7 digital storefronts, HTTPS security, digital payment gateways (cards/MFS), real-time order tracking, and targeted digital marketing.

---

## D. Security and Practical Applications

### Q13. Discuss major Internet security threats and preventive measures.
1. **Phishing:** Fake emails/links stealing passwords or banking OTPs.
2. **Malware:** Viruses/trojans infecting devices from unsafe downloads.
3. **Spyware:** Hidden software secretly recording keystrokes or browsing habits.
4. **Ransomware:** Encrypting personal/company files and demanding ransom.
5. **Identity Theft:** Using stolen personal data/NID for fraud.
6. **Unsafe Public Wi-Fi:** Hackers sniffing unencrypted traffic on free café/airport Wi-Fi.

**Preventive Measures:** Use strong unique passwords + MFA, verify HTTPS before entering info, avoid clicking unknown links, use updated antivirus and firewalls, use a VPN on public Wi-Fi, and keep regular offline backups.

---

### Q14. What is Net Neutrality? Explain its principles and impact.
**Definition:**  
**Net Neutrality** is the principle that Internet Service Providers (ISPs) must treat **all internet traffic equally**—without blocking, slowing down, or charging extra fees for specific websites, apps, or services.

**Impact:**
- **ISPs:** Cannot play favorites or sell "fast lanes" to rich companies, though they still manage overall network congestion fairly.
- **Consumers:** Free to access any legal website or app at the same speed they paid for.
- **Businesses & Digital Innovation:** Small startups can compete fairly with tech giants on equal internet speed, encouraging new ideas and growth.

---

### Q15. Design infrastructure & security for a Government Internet-based citizen portal.
1. **Internet Connectivity and ISP Selection:** Subscribe to at least two separate Tier-1/redundant fiber ISPs with high bandwidth and DDoS protection so the portal stays up 24/7.
2. **Domain Registration and DNS Configuration:** Register an official `.gov.bd` domain with **DNSSEC** enabled and redundant authoritative DNS servers to prevent DNS hijacking.
3. **Web Server and Application Hosting:** Host on clustered, load-balanced web/application servers (with a Tier III/IV primary data centre + remote DR site).
4. **HTTPS and SSL/TLS Certificates:** Enforce **HTTPS (TLS 1.3)** across all pages with valid CA certificates and HSTS.
5. **Firewall and Proxy Server:** Place **Next-Gen Firewalls (NGFW)**, **WAF**, and **Reverse Proxy** load balancers in front of servers to filter bad traffic and hide internal IPs.
6. **User Authentication and Access Control:** Verify citizens with **NID/e-KYC + OTP/MFA**, and enforce strict RBAC and MFA for government staff admins.
7. **Data Protection and Cybersecurity:** Encrypt databases at rest (AES-256), prevent SQLi/XSS/CSRF in code, monitor logs via 24/7 **SIEM**, and run regular **VAPT** audits.
8. **Backup, Monitoring, and Disaster Recovery:** Take automated daily encrypted off-site backups, monitor uptime 24/7, and maintain a tested DR site for quick failover.
