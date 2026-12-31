# Chapter 11: Networking and Operating Systems

> **Exam Style:** Simple, clear, and easy-to-remember points for Bangladesh Bank AD (ICT) Written Exam.

---

## A. Computer Networking Fundamentals

### Q1. What is Computer Networking? Explain PAN, LAN, MAN, and WAN.
**Computer Networking** is connecting two or more computers and devices together so they can share data, files, internet, and hardware (like printers).

| Type | Full Form & Range | Characteristics | Applications |
|---|---|---|---|
| **PAN** | Personal Area Network (~10 meters) | Connects personal devices around one person (Bluetooth, USB) | Smartwatch to phone, wireless earphones |
| **LAN** | Local Area Network (One room, building, or office) | High speed (100 Mbps–10 Gbps), private, low cost | Office PCs, bank branch computers, home Wi-Fi |
| **MAN** | Metropolitan Area Network (Across a city, 5–50 km) | Connects multiple LANs within a city using fiber | City-wide cable network, bank branches in Dhaka |
| **WAN** | Wide Area Network (Countries or global) | Largest coverage, uses leased lines, satellite, MPLS | **The Internet**, connecting head office to nationwide branches |

---

### Q2. Explain the OSI Reference Model with a diagram, layers, devices, and protocols.
The **OSI (Open Systems Interconnection)** model is a 7-layer standard framework showing how data travels from one computer's app to another over a network.

```text
[7. Application]  ── HTTP, FTP, SMTP, DNS       (User interface / Apps)
[6. Presentation] ── SSL/TLS, JPEG, ASCII       (Encryption, compression, format)
[5. Session]      ── NetBIOS, RPC, PPTP         (Starts, manages, ends sessions)
[4. Transport]    ── TCP, UDP                   (Reliable end-to-end delivery, Ports)
[3. Network]      ── IP, ICMP, OSPF  [Router]   (IP addressing & best path routing)
[2. Data Link]    ── Ethernet, MAC   [Switch]   (Frames, MAC address, error check)
[1. Physical]     ── Cables, Fiber   [Hub]      (Raw bits 0/1 over wires/signals)
```

- **Layers 1–3 (Hardware/Network):** Handle bits, MAC addresses (Switches), and IP routing (Routers).
- **Layer 4 (Transport):** Splits data into segments and ensures reliable delivery (TCP) or fast delivery (UDP).
- **Layers 5–7 (Software/Host):** Manage sessions, encrypt/format data, and serve user applications.

---

### Q3. Explain the TCP/IP Model, compare OSI vs TCP/IP, and compare TCP vs UDP.
The **TCP/IP Model** is the practical 4-layer model used by the modern internet:
1. **Application Layer** (combines OSI Layers 5–7: HTTP, DNS, SMTP)
2. **Transport Layer** (TCP, UDP)
3. **Internet Layer** (IP, ICMP, ARP)
4. **Network Access / Link Layer** (combines OSI Layers 1–2: Ethernet, Wi-Fi)

**OSI vs TCP/IP:** OSI has **7 layers** and is a theoretical teaching standard; TCP/IP has **4 layers**, was built alongside real protocols, and powers the actual internet.

**TCP vs UDP:**

| Feature | TCP (Transmission Control Protocol) | UDP (User Datagram Protocol) |
|---|---|---|
| **Connection** | Connection-oriented (3-way handshake) | Connectionless (sends without handshake) |
| **Reliability** | **Reliable** (guarantees delivery, resends lost packets, keeps order) | **Unreliable** (no guarantee, no resend) |
| **Speed / Overhead** | Slower, higher overhead | Very fast, lightweight |
| **Best Use** | Web browsing (HTTPS), banking, email, file transfer | Live video calls, online gaming, VoIP, DNS lookups |

---

### Q4. What is an IP Address? Explain IPv4, IPv6, Subnetting, CIDR, and Public vs Private IP.
An **IP Address** is a unique numerical label assigned to every device on a network so data knows where to go.

- **IPv4:** **32-bit** address written as 4 decimal numbers (`192.168.1.1`). Supports ~4.3 billion addresses (running out).
- **IPv6:** **128-bit** address written in hexadecimal (`2001:0db8::1`). Supports virtually unlimited addresses (`3.4 × 10³⁸`) and better built-in security.
- **Subnetting & Subnet Mask:** Dividing one large network into smaller sub-networks (*subnets*) to improve security and reduce traffic. A **Subnet Mask** (e.g., `255.255.255.0`) shows which part of the IP is the **Network ID** and which is the **Host ID**.
- **CIDR Notation:** Short way to write subnet masks using a slash (e.g., `192.168.1.0/24` means the first 24 bits are the network part).
- **Public vs Private IP:**
  - *Public IP:* Unique worldwide, routable on the internet (assigned by ISP).
  - *Private IP:* Used inside local LANs (e.g., `10.x.x.x`, `172.16–31.x.x`, `192.168.x.x`), free to reuse, needs NAT to reach the internet.

---

### Q5. What is DNS? How does it work? Differentiate DNS, DHCP, and NAT.
**DNS (Domain Name System)** works like the internet's phonebook—it translates human-friendly domain names (like `bb.org.bd`) into IP addresses (like `103.x.x.x`).

**How DNS Resolution Works:**
User types URL → Browser checks local cache → asks **Recursive Resolver** (ISP) → asks **Root Server** (`.` ) → asks **TLD Server** (`.bd` / `.com`) → asks **Authoritative Name Server** → returns IP address → Browser connects to the web server.

**DNS vs DHCP vs NAT:**
- **DNS:** Converts domain names (`google.com`) to IP addresses.
- **DHCP (Dynamic Host Configuration Protocol):** Automatically assigns IP addresses, subnet masks, and gateways to devices joining a network.
- **NAT (Network Address Translation):** Translates internal **Private IPs** into a single **Public IP** (and back) so many office devices can share one internet connection safely.

---

### Q6. What is Routing? Explain Static vs Dynamic Routing, RIP/OSPF/BGP, and Router vs Switch vs Hub.
**Routing** is the process of selecting the best path to send data packets from a source network to a destination network.
- **Static Routing:** Network admins manually enter routes. *(Simple and secure for small networks, but doesn't auto-fix if a link breaks.)*
- **Dynamic Routing:** Routers automatically learn and update best paths using routing protocols when traffic or links change.
  - **RIP:** Uses hop count (simple, small networks, max 15 hops).
  - **OSPF:** Uses link-state/shortest path (fast, widely used inside large enterprises/banks).
  - **BGP:** The main protocol of the **Internet** that exchanges routes between different ISPs and autonomous systems.

**Router vs Switch vs Hub:**
- **Hub (Layer 1):** Dumb device; broadcasts data to *all* ports (slow, insecure).
- **Switch (Layer 2):** Smart LAN device; sends frames only to the exact target **MAC address**.
- **Router (Layer 3):** Connects *different networks* (LAN to WAN/Internet) and forwards packets using **IP addresses**.

---

## B. Network Security and Administration

### Q7. What is a Firewall? Explain its types and role.
A **Firewall** is a network security barrier (hardware or software) that monitors incoming and outgoing traffic and blocks unauthorized access based on security rules.

**Types:**
1. **Packet Filtering Firewall:** Checks basic header rules (Source/Destination IP, Port) packet by packet; fast but basic.
2. **Stateful Inspection Firewall:** Tracks the state of active connections (knows if an incoming packet belongs to a valid outgoing request).
3. **Proxy Firewall (Application-Level):** Acts as a middleman that inspects full application messages (like HTTP) before passing them on.
4. **Next-Generation Firewall (NGFW):** Combines stateful firewall + **Deep Packet Inspection (DPI)**, **IPS**, application control, and antivirus/threat intelligence.

---

### Q8. What is a VPN? Explain Site-to-Site VPN vs Remote Access VPN.
A **VPN (Virtual Private Network)** creates a secure, **encrypted tunnel** over a public network (the internet) so data travels privately as if on a direct private cable.

- **Site-to-Site VPN:** Connects two entire office networks together permanently (e.g., a bank's Head Office firewall to a Branch Office router over the internet using IPsec).
- **Remote Access VPN:** Connects an individual employee's laptop or phone securely to the company network when working from home or traveling.

---

### Q9. What are IDS and IPS? Explain their differences.
- **IDS (Intrusion Detection System):** Watches network traffic passively (like a security camera), detects suspicious patterns or attacks, and **raises an alert** for admins.
- **IPS (Intrusion Prevention System):** Sits directly in the traffic path (like a security guard), detects attacks, and **actively blocks/drops** malicious traffic in real time.

---

## C. Operating System Fundamentals

### Q10. What is an Operating System (OS)? Explain its functions and types.
An **Operating System** is system software that manages computer hardware and provides a platform for users and application programs to run.

**Major Functions:** Process management, Memory management, File system management, Device/I-O management, and Security/Access control.

**Types of OS:**
1. **Batch OS:** Groups similar jobs into batches and runs them without direct user interaction.
2. **Multiprogramming OS:** Keeps several programs in RAM at once so CPU never sits idle.
3. **Multitasking / Time-Sharing OS:** Rapidly switches CPU time between users/apps so many tasks feel simultaneous (e.g., Windows, Linux).
4. **Distributed OS:** Manages a group of separate computers so they act like one unified system.
5. **Real-Time OS (RTOS):** Guarantees strict, instant response within fixed time deadlines (used in medical machines, ATMs, aircraft).

---

### Q11. What is a Process? Explain Process States with a diagram and differentiate Process vs Thread.
A **Process** is a program currently in execution (with its own memory, CPU state, and resources).

**Process State Transition Diagram:**
```text
[New] ──► [Ready] ◄────(Time slice over)──── [Running] ──► [Terminated]
             ▲                                  │
             └──── (I/O Done) ──── [Waiting/Blocked] ◄── (Needs I/O)
```
1. **New:** Process is being created.
2. **Ready:** Loaded in RAM, waiting for CPU.
3. **Running:** Currently executing on the CPU.
4. **Waiting (Blocked):** Paused, waiting for I/O (like disk read or user input).
5. **Terminated:** Finished execution.

**Process vs Thread:** A **Process** is an independent program with its own separate memory space (heavyweight); a **Thread** is the smallest unit of execution *inside* a process that shares memory with sibling threads (lightweight and fast).

---

### Q12. What is CPU Scheduling? Explain FCFS, SJF, Priority, and Round Robin.
**CPU Scheduling** decides which process in the Ready Queue gets the CPU next to maximize efficiency and fairness.

| Algorithm | How It Works | Advantage | Disadvantage |
|---|---|---|---|
| **FCFS (First-Come, First-Served)** | Runs processes in arrival order | Very simple, no starvation | Long process delays short ones (*Convoy Effect*) |
| **SJF (Shortest Job First)** | Runs the shortest CPU burst first | Gives minimum average waiting time | Hard to know job length in advance; long jobs can starve |
| **Priority Scheduling** | Runs highest priority task first | Important system tasks finish fast | Low-priority tasks may starve *(fixed by Aging)* |
| **Round Robin (RR)** | Gives each process a small fixed **time quantum** in rotation | Fair, great response time for multitasking | Too small quantum causes high context-switch overhead |

---

### Q13. What is Deadlock? Explain its 4 conditions and handling methods.
**Deadlock** is a stuck situation where two or more processes wait forever for resources held by each other, so none can move forward.

**Four Necessary Conditions (Coffman Conditions):**
1. **Mutual Exclusion:** Resources cannot be shared simultaneously.
2. **Hold and Wait:** A process holds at least one resource while waiting for another.
3. **No Preemption:** Resources cannot be forcefully taken away until released.
4. **Circular Wait:** Process A waits for B, and B waits for A (a closed loop).

**Handling Techniques:**
- **Prevention:** Design the system to break at least one of the 4 conditions (e.g., request all resources upfront).
- **Avoidance:** Check safety before granting resources (e.g., **Banker's Algorithm**).
- **Detection & Recovery:** Allow deadlocks, detect cycles using resource graphs, and kill/roll back a process to break the tie.

---

### Q14. What is Virtual Memory? Explain Paging, Segmentation, Demand Paging, and Page Replacement.
**Virtual Memory** lets a computer run programs larger than physical RAM by keeping active parts in RAM and inactive parts on disk (*swap space*).

- **Paging:** Splits physical memory into fixed-size **Frames** and process memory into equal **Pages** (avoids external fragmentation).
- **Segmentation:** Splits a program into logical, variable-sized blocks like Code, Data, and Stack.
- **Demand Paging:** Loads a page into RAM *only when the CPU actually needs it* (reduces startup memory use).

**Page Replacement Algorithms** (when RAM is full, deciding which old page to swap out):
- **FIFO (First-In, First-Out):** Removes the oldest loaded page (simple, but can suffer *Belady's Anomaly*).
- **LRU (Least Recently Used):** Removes the page not used for the longest time (very practical and efficient).
- **Optimal:** Removes the page that will not be needed for the longest time in the future (best theoretical benchmark, impossible to predict perfectly in real time).

---

## D. Practical and Analytical Questions

### Q15. Design a secure, reliable network and server infrastructure for a multi-branch commercial bank.
1. **LAN and WAN Architecture:** Build high-speed Gigabit/10G switched **LANs** inside Head Office and branches (with VLANs separating staff, ATM, CCTV, and guest Wi-Fi), connected via redundant **MPLS / Fiber WAN** links.
2. **IP Addressing and Subnetting:** Use structured Private IP addressing (e.g., `10.<branch_id>.<vlan>.0/24`) with CIDR subnetting so every branch and department is cleanly isolated.
3. **Router, Switch, and Firewall Configuration:** Place redundant Layer-3 switches and dual-ISP routers at each branch, protected by **Next-Gen Firewalls (NGFW)** allowing only strict bank traffic.
4. **VPN-Based Branch Connectivity:** Use encrypted **Site-to-Site IPsec VPN** tunnels over backup broadband links if the primary MPLS fiber goes down, plus MFA-protected **Remote Access VPN** for authorized admins.
5. **DNS and DHCP Services:** Run redundant internal DNS servers (Active Directory integrated) and DHCP servers per branch with MAC filtering/port security to block rogue devices.
6. **Network Monitoring and Intrusion Detection:** Deploy **IDS/IPS**, SNMP monitoring tools, and a central **SIEM** to track uptime, latency, and cyber threats 24/7.
7. **Server Operating System Administration:** Run hardened enterprise Linux/Windows Server OS on virtualized hosts with timely patch management, RBAC, and Least Privilege.
8. **Backup, Redundancy, and Disaster Recovery:** Use dual power/ISP links (`N+1`), load balancers, regular encrypted backups, and a remote **DR site** tested twice a year.
