# Chapter 18: Data Centre, Cloud Computing and Virtualization

> **Exam Style:** Simple, clear, and easy-to-remember points for Bangladesh Bank AD (ICT) Written Exam.

---

## A. Data Centre

### Q1. What is a Data Centre? Explain its major components.
**Definition:**  
A **Data Centre** is a dedicated physical facility that houses computer systems, servers, storage devices, and networking equipment to store, process, manage, and share large amounts of data safely and reliably (24/7).

**Major Components:**
1. **Servers:** High-performance computers (rack, blade, or tower servers) that run applications, process transactions, and serve user requests.
2. **Storage Systems:** Devices like SAN (Storage Area Network), NAS (Network Attached Storage), SSDs, and hard drives that safely store databases, files, and backups.
3. **Networking Equipment:** Routers, switches, firewalls, load balancers, and high-speed fiber cables that connect servers internally and link the data centre to the internet.
4. **Power Supply:** Uninterruptible Power Supply (UPS), backup diesel generators, and dual power feeds to ensure zero power failure during electricity outages.
5. **Cooling Systems:** Precision air conditioning (CRAC/CRAH), hot/cold aisle containment, and liquid cooling to remove heat and prevent hardware damage.
6. **Security Infrastructure:**
   - *Physical Security:* Biometric access, CCTV cameras, security guards, and fire suppression systems.
   - *Cybersecurity:* Firewalls, Intrusion Detection/Prevention Systems (IDS/IPS), and access control.

---

### Q2. Explain the different types of Data Centres with their advantages and limitations.
1. **Enterprise Data Centre:** Owned, built, and operated by a single organization for its own internal use (e.g., a bank's own data centre).
   - *Advantages:* Full control over data, security, and hardware.
   - *Limitations:* Very high setup and maintenance cost; requires skilled staff.
2. **Colocation Data Centre (Colo):** An organization rents physical space, power, cooling, and security inside a third-party facility, while bringing its own servers.
   - *Advantages:* Saves building/cooling costs; reliable power and internet.
   - *Limitations:* Organization still has to buy and manage its own hardware; less flexibility than cloud.
3. **Managed Services Data Centre:** A third-party provider owns the infrastructure and also manages operations (monitoring, updates, backup) for the client.
   - *Advantages:* Reduces burden on internal IT staff; predictable monthly cost.
   - *Limitations:* Less direct control; depends on the service provider's quality.
4. **Cloud Data Centre:** Large, virtualized facilities operated by cloud providers (e.g., AWS, Azure, Google Cloud) where users rent computing resources over the internet.
   - *Advantages:* Pay-as-you-go pricing, instant scaling, no hardware management.
   - *Limitations:* Ongoing subscription cost; requires strong internet; potential data privacy or vendor lock-in concerns.

---

### Q3. What is Data Centre Tier Classification? Explain Tier I, II, III, and IV.
**Definition:**  
**Data Centre Tier Classification** (developed by the Uptime Institute) is a standard system (Tier I to Tier IV) used to measure a data centre's **reliability, uptime, redundancy, and fault tolerance**.

| Feature | Tier I (Basic) | Tier II (Redundant Components) | Tier III (Concurrently Maintainable) | Tier IV (Fault Tolerant) |
|---|---|---|---|---|
| **Availability (Uptime)** | 99.671% | 99.741% | 99.982% | 99.995% |
| **Max Downtime / Year** | ~28.8 hours | ~22 hours | ~1.6 hours | ~26.3 minutes |
| **Redundancy** | No redundancy (N) | Partial component redundancy (N+1) | Redundant components + dual power/cooling paths (N+1) | Full redundancy of every system and path (2N / 2N+1) |
| **Fault Tolerance** | Stops during failure or maintenance | Stops during path failure or major maintenance | Survives planned maintenance without downtime | Survives both unplanned faults and maintenance with zero downtime |
| **Use Case** | Small businesses | Growing companies | Large enterprises, e-commerce | Banks, central banks, critical systems |

---

### Q4. What is Disaster Recovery (DR) in a Data Centre? Explain RTO, RPO, backup, and BCP.
**Disaster Recovery (DR):**  
Disaster Recovery is the set of policies, tools, and procedures used to restore IT systems, data, and operations quickly after a natural disaster, power failure, hardware crash, or cyberattack.

**Key Concepts:**
- **RTO (Recovery Time Objective):** The maximum acceptable time a system can stay down after a disaster. *(Example: If RTO is 1 hour, the bank's app must be back online within 1 hour.)*
- **RPO (Recovery Point Objective):** The maximum acceptable amount of data loss measured in time. *(Example: If RPO is 15 minutes, backups/replication must happen at least every 15 minutes so no more than 15 minutes of data is lost.)*
- **Backup:** Making regular copies of data (full, incremental, or differential) and storing them safely at an off-site or cloud location so lost files can be restored.
- **Business Continuity Planning (BCP):** A broader plan that keeps the **entire business** running during and after a disaster—covering not just IT systems (DR), but also staff, backup offices, communication, and customer service.

---

### Q5. What is Data Centre Infrastructure Management (DCIM)? Explain its role.
**Definition:**  
**DCIM (Data Centre Infrastructure Management)** is a software tool that connects IT systems and facility equipment (power, cooling) to monitor, measure, and manage a data centre from a single dashboard.

**How DCIM Helps:**
1. **Power Consumption Monitoring:** Tracks electricity usage of servers and racks, calculates PUE (Power Usage Effectiveness), and detects wasted energy.
2. **Cooling Management:** Monitors temperature and humidity across racks to prevent overheating and save cooling costs.
3. **Server Utilization:** Identifies idle or overloaded servers so workloads can be balanced properly.
4. **Capacity Planning:** Shows remaining rack space, power, and cooling capacity before adding new hardware.
5. **Operational Efficiency:** Sends real-time alerts for hardware faults, reduces manual work, lowers energy bills, and prevents unexpected downtime.

---

## B. Cloud Computing

### Q6. What is Cloud Computing? Explain NIST characteristics, advantages, and limitations.
**Definition:**  
**Cloud Computing** is the on-demand delivery of computing resources (servers, storage, databases, software, networking) over the internet with pay-as-you-go pricing.

**Five Essential Characteristics (NIST):**
1. **On-Demand Self-Service:** Users can automatically get servers or storage anytime without waiting for human approval.
2. **Broad Network Access:** Services are available over the internet from any device (laptop, mobile, tablet).
3. **Resource Pooling:** The provider shares physical resources among multiple users safely (multi-tenancy).
4. **Rapid Elasticity:** Resources can grow or shrink quickly based on user traffic.
5. **Measured Service:** Usage is automatically tracked and billed (pay only for what you use).

**Advantages:** Lower upfront cost, fast deployment, easy scaling, global access, and automatic backups/updates.  
**Limitations:** Requires reliable internet, ongoing operational costs, security/privacy worries, limited control over underlying hardware, and vendor lock-in risk.

---

### Q7. Explain IaaS, PaaS, and SaaS with examples and differences.
1. **IaaS (Infrastructure as a Service):** Provides virtual servers, storage, and networking. Users manage the OS, apps, and data. *(Examples: AWS EC2, Microsoft Azure VMs, Google Compute Engine)*
2. **PaaS (Platform as a Service):** Provides a ready environment (OS, runtime, database tools) so developers can just build and deploy apps. *(Examples: Google App Engine, Heroku, Azure App Service)*
3. **SaaS (Software as a Service):** Provides complete, ready-to-use software over a browser. Users just log in and use it. *(Examples: Gmail, Microsoft 365, Zoom, Salesforce)*

**Differences:**

| Point | IaaS | PaaS | SaaS |
|---|---|---|---|
| **What User Gets** | Virtual hardware (VM, storage, network) | App development & hosting platform | Complete software via web/app |
| **Who Uses It** | System/Network Administrators | Software Developers | End Users / Business Staff |
| **User Manages** | OS, middleware, runtime, apps, data | Only Applications and Data | Only User Settings & Data |
| **Control Level** | Highest control | Medium control | Lowest control (easiest to use) |

---

### Q8. Explain cloud deployment models. Which model is best for banks and government organizations?
**Deployment Models:**
1. **Public Cloud:** Services are owned by a third-party provider and shared over the public internet (e.g., AWS, Azure).
2. **Private Cloud:** Dedicated exclusively to one organization—either hosted on-premises or by a private provider.
3. **Hybrid Cloud:** Combines Private Cloud and Public Cloud so data and apps can move between them.
4. **Community Cloud:** Shared by several organizations with common goals and security rules (e.g., multiple banks or government agencies).

**Most Suitable for Banks and Government Organizations:**  
**Private Cloud** or **Hybrid Cloud** (or **Community Cloud** among regulated banks) is the best choice.  
**Justification:**
- **Strict Security & Privacy:** Sensitive customer financial records and national data must stay inside private infrastructure under full control.
- **Regulatory Compliance:** Central banks (like Bangladesh Bank) require local data storage (data residency) and strict auditability, which Private/Hybrid Cloud satisfies.
- **Flexibility (in Hybrid):** Banks can keep core banking databases in their **Private Cloud** while running public websites, testing, or non-sensitive apps in the **Public Cloud**.

---

### Q9. What is Multi-Cloud and Hybrid Cloud? How to avoid vendor lock-in?
- **Multi-Cloud:** Using services from **two or more different public cloud providers** at the same time (e.g., AWS for computing and Google Cloud for AI/analytics).
- **Hybrid Cloud:** Connecting a **Private Cloud** (or on-premises data centre) with one or more **Public Clouds** so they work together as one system.

**Differences:**
- *Multi-Cloud* focuses on multiple public vendors to pick best features and avoid relying on one vendor.
- *Hybrid Cloud* focuses on mixing private security with public cloud flexibility.

**How Multi-Cloud Avoids Vendor Lock-In:**
1. **Portability:** Using open-source tools (like Docker and Kubernetes) makes apps easy to move between AWS, Azure, and GCP.
2. **No Single-Vendor Dependency:** Standard APIs and open databases (like PostgreSQL) prevent reliance on proprietary vendor services.
3. **Better Bargaining Power & Resilience:** If one cloud provider raises prices or faces an outage, workloads can shift to another provider.

---

### Q10. Discuss the security challenges of cloud computing.
1. **Data Privacy:** Sensitive customer data stored on shared external servers faces risks of unauthorized access or legal jurisdiction issues.
2. **Identity and Access Management (IAM):** Weak passwords, missing Multi-Factor Authentication (MFA), or overly broad user permissions allow attackers to take over accounts.
3. **Encryption:** Data must be encrypted both *in transit* (SSL/TLS) and *at rest* (AES-256), with safe key management; weak encryption exposes data.
4. **Shared Responsibility Model:** Many breaches happen because users mistakenly think the cloud provider secures *everything*. In reality, the provider secures the **cloud infrastructure**, while the customer must secure their **data, accounts, OS updates, and configurations**.
5. **Cloud Misconfiguration Risks:** Leaving storage buckets public (e.g., open AWS S3), keeping default passwords, or opening firewall ports by mistake is one of the top causes of cloud data leaks.

---

## C. Virtualization and Containerization

### Q11. What is Virtualization? Explain Hypervisor and Type 1 vs Type 2 Hypervisors.
**Virtualization:**  
Virtualization is a technology that uses software to divide one physical computer (server) into multiple isolated **Virtual Machines (VMs)**, each running its own OS and applications independently.

**Role of a Hypervisor:**  
A **Hypervisor** (Virtual Machine Monitor) is the software layer that creates, runs, and manages VMs by allocating physical CPU, RAM, storage, and network resources to each VM.

| Feature | Type 1 Hypervisor (Bare-Metal) | Type 2 Hypervisor (Hosted) |
|---|---|---|
| **Installation** | Installed directly on physical hardware (no host OS) | Installed on top of an existing Host OS (Windows/macOS/Linux) |
| **Performance** | Very fast, low overhead | Slower (goes through Host OS) |
| **Security & Reliability** | High; used in enterprise data centres | Moderate; depends on Host OS stability |
| **Examples** | VMware ESXi, Microsoft Hyper-V, KVM | VirtualBox, VMware Workstation, Parallels |

---

### Q12. Differentiate between a Virtual Machine (VM) and a Container.

| Feature | Virtual Machine (VM) | Container |
|---|---|---|
| **Architecture** | Includes full Guest OS + libraries + app; runs on a Hypervisor | Shares the Host OS kernel; packages only app + libraries; runs on Container Engine (e.g., Docker) |
| **Size & Boot Time** | Heavy (GBs); takes minutes to boot | Lightweight (MBs); starts in seconds |
| **Resource Utilization** | Uses more CPU and RAM (each VM runs a full OS) | Very efficient; runs many containers on one server |
| **Isolation** | Strong hardware-level isolation | Process-level OS isolation |
| **Use Cases** | Running different OS types (Windows & Linux on one server), legacy apps | Microservices, cloud-native apps, CI/CD, fast scaling |

---

### Q13. What is Server Virtualization? Explain its benefits.
**Server Virtualization** is the process of dividing one physical server into multiple virtual servers using a hypervisor, where each virtual server acts like an independent machine.

**Benefits:**
1. **Server Consolidation:** Replaces many under-used physical servers with fewer powerful servers, saving space and electricity.
2. **Better Resource Utilization:** Increases CPU and RAM usage from 10–15% up to 70–80% instead of wasting hardware capacity.
3. **Scalability:** New virtual servers can be created or resized in minutes when demand increases.
4. **Cost Reduction:** Cuts hardware purchase, power, cooling, and maintenance expenses.
5. **Disaster Recovery:** VMs are stored as files/snapshots, so they can be backed up, cloned, and moved to another server in minutes during a failure.

---

## D. Advanced Concepts and Practical Applications

### Q14. What is Software-Defined Data Centre (SDDC)?
**Definition:**  
A **Software-Defined Data Centre (SDDC)** is a modern data centre where **all infrastructure**—compute, networking, storage, and security—is virtualized and controlled automatically through software instead of manual hardware configuration.

**How Its Three Parts Work Together:**
1. **Compute Virtualization:** Turns physical servers into pools of CPU and RAM managed by software (hypervisors).
2. **Software-Defined Networking (SDN):** Separates network control from physical switches/routers so admins can create virtual networks, firewalls, and routing rules through software.
3. **Software-Defined Storage (SDS):** Combines disks from many servers into one flexible virtual storage pool controlled by software policies.

Together, they create an automated, programmable infrastructure that can provision apps, balance loads, and recover from faults in minutes.

---

### Q15. Design a highly available Data Centre for a Financial Institution (Online Banking, Payment Processing, Databases).
To ensure **24/7 uptime, zero data loss, and strong security**, the financial institution should build a **Tier III / Tier IV** infrastructure:

1. **Primary and Disaster Recovery (DR) Sites:**
   - Build a **Primary Data Centre (DC)** in one geographic zone and a **DR Site** in a separate seismic/flood zone (>100 km away) in an Active-Active or Active-Passive setup.
2. **Server and Storage Redundancy:**
   - Use clustered servers (`N+1` or `2N`), dual power supplies, RAID storage, and dual-controller SAN/NAS so no single hardware failure stops operations.
3. **Network Redundancy and Load Balancing:**
   - Maintain at least two separate ISP fiber links, redundant core switches/routers, and **Load Balancers** to distribute online banking traffic evenly and reroute automatically if a link fails.
4. **Virtualization and Cloud Integration:**
   - Use Type-1 Hypervisors/SDDC for quick server scaling and live migration. Adopt a **Hybrid Cloud** model: keep core banking and customer databases on the Private Cloud, and use Public Cloud for non-sensitive workloads or burst capacity.
5. **Data Backup and Replication:**
   - Perform **synchronous replication** (near-zero RPO) for critical payment/database transactions to a nearby secondary site, **asynchronous replication** to the remote DR site, plus daily encrypted off-site backups.
6. **Cybersecurity and Physical Security:**
   - *Cyber:* Next-Gen Firewalls (NGFW), WAF, IDS/IPS, SIEM monitoring, MFA/RBAC, end-to-end encryption (TLS 1.3 + AES-256), and regular VAPT audits.
   - *Physical:* Biometric access, mantraps, 24/7 CCTV, UPS, diesel generators, precision cooling, and clean-agent fire suppression.
7. **Business Continuity and Disaster Recovery (BCP & DR):**
   - Set strict targets (e.g., RTO ≤ 15 minutes, RPO ≈ 0–5 minutes), keep documented recovery runbooks, and conduct regular DR drills twice a year.
