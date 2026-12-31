# Chapter 12: Emerging Technologies

> **Exam Style:** Simple, clear, and easy-to-remember points for Bangladesh Bank AD (ICT) Written Exam.

---

## A. Fundamental Concepts

### Q1. What are Emerging Technologies? Discuss the major ones transforming the IT industry.
**Definition:**  
**Emerging Technologies** are new or rapidly developing technologies that are changing how businesses, banks, and societies work today.

**Major Emerging Technologies:**
1. **Artificial Intelligence (AI):** Systems that perform tasks requiring human-like thinking (reasoning, language, vision).
2. **Machine Learning (ML):** A branch of AI where computers learn patterns from data without being explicitly programmed step-by-step.
3. **Blockchain:** A decentralized, tamper-proof digital ledger for secure record-keeping and transactions.
4. **Internet of Things (IoT):** Network of physical sensors and smart devices sharing data over the internet.
5. **Cloud Computing:** On-demand delivery of servers, storage, and software over the internet.
6. **Quantum Computing:** Ultra-powerful computing using quantum physics (qubits) to solve complex problems in seconds.
7. **Robotics:** Programmable machines (physical or software bots/RPA) that automate repetitive or dangerous work.

---

### Q2. Differentiate between AI, Machine Learning (ML), Deep Learning (DL), and Generative AI.

**Relationship:** `AI > Machine Learning > Deep Learning > Generative AI` (each is a specialized subset inside the previous one).

| Technology | What It Is | How It Works | Practical Application |
|---|---|---|---|
| **Artificial Intelligence (AI)** | Broadest field: machines mimicking human intelligence | Rules, logic, search, or learning | Rule-based fraud alerts, chess programs, smart assistants |
| **Machine Learning (ML)** | Subset of AI that learns patterns from past data | Algorithms (Decision Trees, Regression) improve with experience | Credit scoring, spam filtering, churn prediction |
| **Deep Learning (DL)** | Subset of ML using multi-layered **Neural Networks** | Learns complex features automatically from huge datasets | Face recognition (e-KYC), voice-to-text, medical image scans |
| **Generative AI** | Subset of DL that **creates new content** | Trained on massive data (e.g., LLMs, diffusion models) to generate text, code, or images | ChatGPT-style bank assistants, writing code, drafting reports |

---

### Q3. What is Generative AI? How do LLMs work? Discuss applications, limitations, hallucinations, and ethics.
**Generative AI** is a type of AI that creates brand-new text, images, audio, or computer code based on user prompts.

**How Large Language Models (LLMs) Work (High Level):**  
LLMs (like GPT, Gemini, Claude) use **Transformer neural networks** trained on billions of web pages and books. They convert words into numbers (*tokens*), understand context through "attention" mechanisms, and predict the most likely next word step by step to form fluent answers.

- **Applications:** 24/7 multilingual customer chatbots, summarizing long bank reports, writing/testing software code, and translating documents.
- **Limitations:** High computing cost, limited real-time knowledge without external search, and inability to verify facts independently.
- **Hallucination Risks:** LLMs sometimes invent fake facts, wrong numbers, or non-existent references confidently because they predict likely words rather than checking truth.
- **Ethical Considerations:** Data privacy (never paste confidential customer data into public LLMs), algorithmic bias, copyright issues, deepfakes/scams, and job displacement.

---

### Q4. What is IoT? Explain its architecture, components, protocols, and applications.
**Internet of Things (IoT)** is a network of everyday physical devices embedded with sensors and software that collect and exchange data over the internet automatically.

**Architecture (4 Layers):**
1. **Sensing / Device Layer:** Sensors (temperature, GPS, biometrics) and actuators.
2. **Network Layer:** Sends data via **MQTT, CoAP, HTTP, Wi-Fi, Bluetooth, Zigbee, or 4G/5G**.
3. **Processing / Middleware Layer:** Cloud or Edge servers storing and analyzing sensor data.
4. **Application Layer:** Dashboards and mobile apps showing alerts and insights.

**Applications:**
- *Smart Cities:* Smart traffic lights, waste bins, and street lighting.
- *Industries (IIoT):* Predictive machine maintenance in factories.
- *Financial Institutions:* Smart ATM monitoring (temperature, tampering sensors), GPS-tracked cash-in-transit vans, and IoT biometric locks in bank vaults.

---

## B. Advanced Technologies

### Q5. What is Blockchain Technology? Explain its architecture, consensus mechanisms, and non-crypto uses.
**Architecture:**  
A distributed peer-to-peer network where each **block** contains transactions, a timestamp, and the cryptographic **hash** of the previous block—forming an unbreakable chain.

**Consensus Mechanisms (How nodes agree without a middleman):**
- **Proof of Work (PoW):** Nodes solve hard math puzzles (secure, but slow and high energy—e.g., Bitcoin).
- **Proof of Stake (PoS):** Validators lock up coins as stake to verify blocks (fast, low energy—e.g., Ethereum).
- **PBFT / Proof of Authority (PoA):** Pre-approved trusted nodes vote to validate blocks quickly (ideal for private/banking blockchains).

**Applications Beyond Cryptocurrency:** Supply chain tracking (food/medicine authenticity), tamper-proof land records, cross-border trade finance, digital identity, and academic certificates.

---

### Q6. What is Quantum Computing? Explain Qubit, Superposition, Entanglement, and Classical vs Quantum Computing.
**Quantum Computing** uses laws of quantum physics to process information far faster than traditional computers for specific complex problems.

- **Qubit (Quantum Bit):** The basic unit of quantum info; unlike a classical bit (`0` or `1`), a qubit can represent `0`, `1`, or both at once.
- **Superposition:** A qubit's ability to exist in multiple states (`0` and `1`) simultaneously until measured—allowing parallel evaluation of many possibilities.
- **Entanglement:** Two or more qubits become linked so changing one instantly affects the other, even far apart.

**Classical vs Quantum Computing:**

| Feature | Classical Computing | Quantum Computing |
|---|---|---|
| **Basic Unit** | Bit (`0` OR `1`) | Qubit (`0`, `1`, or Superposition of both) |
| **Processing** | Sequential / standard parallel | Massive quantum parallelism |
| **Best For** | Everyday apps, web, databases, banking ERP | Cryptography breaking, drug discovery, complex optimization |
| **Stability** | Very stable at room temperature | Fragile; needs extreme cooling near absolute zero |

---

### Q7. What is Edge Computing? Differentiate Edge, Fog, and Cloud Computing.
**Edge Computing** processes data directly on or right next to the device where data is generated (e.g., inside an ATM, factory camera, or smartphone) instead of sending everything far away to a cloud server.

| Feature | Cloud Computing | Fog Computing | Edge Computing |
|---|---|---|---|
| **Where Processing Happens** | Far away in centralized data centres | On local network gateways / routers near devices | Directly on the device or immediate edge server |
| **Latency (Delay)** | Highest | Low | **Lowest (Near real-time)** |
| **Bandwidth Use** | High (sends all raw data to cloud) | Medium | Very low (processes locally, sends only summaries) |

**Advantages of Edge in Real-Time Apps:** Instant response (milliseconds) for self-driving cars, live ATM fraud/tamper alerts, and continues working even if the main internet drops.

---

### Q8. What is RPA? Explain Attended vs Unattended Automation and banking applications.
**Robotic Process Automation (RPA)** uses software bots to perform rule-based, repetitive digital office tasks automatically.

- **Attended Automation:** Bots run on an employee's PC and work **alongside the human** when triggered (e.g., helping a bank call-centre agent pull customer details across 3 apps in one click).
- **Unattended Automation:** Bots run **24/7 automatically on servers** without human help, triggered by schedules or emails (e.g., overnight reconciliation or bulk KYC checks).

**Banking Applications:** Account opening data entry, loan document checks, AML compliance reporting, card dispute processing, and daily ledger reconciliation.

---

### Q9. What is 5G Technology? Explain its features and potential applications in Bangladesh.
**5G** is the fifth-generation mobile network designed to deliver ultra-fast wireless internet and connect massive numbers of devices.

**Major Features:**
1. **High Bandwidth:** Download speeds up to 1–10 Gbps (10x–100x faster than 4G).
2. **Ultra-Low Latency:** Delay as low as 1 millisecond (vital for real-time apps).
3. **Massive Device Connectivity:** Supports up to 1 million IoT devices per sq. km.
4. **Network Slicing:** Splits one physical 5G network into separate virtual slices—e.g., a super-secure slice for banks and a normal slice for video streaming.

**Applications in Bangladesh:** Mobile banking/cashless booths anywhere, smart agriculture sensors, remote telemedicine in rural clinics, smart traffic in Dhaka, and Industry 4.0 automation in garments/factories.

---

### Q10. What is Extended Reality (XR)? Explain VR, AR, and MR with examples.
**Extended Reality (XR)** is an umbrella term covering all technologies that blend the real physical world with virtual digital worlds:
1. **Virtual Reality (VR):** Fully digital, computer-made 3D world using a headset; blocks out the real world. *(Example: VR training simulators for pilots or bank security drills.)*
2. **Augmented Reality (AR):** Places digital images/text on top of the real world through a phone camera or glasses. *(Example: Scanning a bank branch brochure to see 3D offers, or Google Maps AR arrows.)*
3. **Mixed Reality (MR):** Combines real and virtual worlds where digital objects actually interact with physical objects in real time. *(Example: Engineers wearing Microsoft HoloLens to repair physical server racks with floating 3D guides.)*

---

## C. Security and Future Technologies

### Q11. What is Post-Quantum Cryptography (PQC)? Why is it needed?
**Definition:**  
**Post-Quantum Cryptography (PQC)** refers to new mathematical encryption algorithms designed to stay secure against attacks from both classical computers and powerful **quantum computers**.

**Why Traditional Algorithms Become Vulnerable:**  
Today's internet security (RSA, ECC, Diffie-Hellman) relies on math problems (like factoring huge numbers) that take classical computers thousands of years to solve. However, a strong quantum computer running **Shor's Algorithm** could crack RSA and ECC in hours—exposing banking logins, TLS connections, and digital signatures.

**Importance:** Adopting quantum-resistant algorithms now protects sensitive banking and national data from "Harvest Now, Decrypt Later" attacks (where hackers store encrypted data today to crack it once quantum computers mature).

---

### Q12. Discuss the applications of AI and ML in cybersecurity.
1. **Anomaly Detection:** Learns normal network traffic and spots unusual spikes (like a hidden data leak at midnight) immediately.
2. **Behavioral Analysis:** Monitors user typing, login times, and device habits (UEBA) to catch stolen accounts or insider threats.
3. **Automated Threat Detection:** Scans emails, links, and files faster than humans to block zero-day malware and phishing before damage happens.
4. **Predictive Security Monitoring:** Studies global attack trends and system logs to predict likely weak spots and alert SIEM teams early.

---

## D. Bangladesh Perspective and Practical Applications

### Q13. Discuss applications of emerging technologies in the banking and financial sector.
- **AI / ML:** 24/7 Bangla/English chatbots, instant fraud blocking, smart credit scoring.
- **Blockchain:** Faster cross-border remittances, tamper-proof trade finance (LCs), interbank audit trails.
- **IoT:** Smart ATM security sensors, biometric vault controls, cash-van GPS tracking.
- **Cloud Computing:** Elastic banking apps, disaster recovery backups, faster product launches.
- **Big Data:** Analyzing millions of daily MFS/card transactions for AML compliance, personalized offers, and risk prediction.

---

### Q14. Discuss opportunities and challenges of adopting emerging technologies in Bangladesh.
**Opportunities:** Modernizing banking and government services (Smart Bangladesh), boosting SME credit, cutting cash costs, expanding rural financial inclusion, and creating high-value IT jobs.  
**Challenges:**
1. **Digital Infrastructure:** Uneven high-speed broadband and power stability outside big cities.
2. **Skilled Workforce:** Shortage of specialists in AI, cybersecurity, cloud, and blockchain.
3. **High Investment:** Expensive initial upgrade costs for legacy bank systems.
4. **Cybersecurity & Data Privacy:** Rising cyber scams and need for strong data protection enforcement.
5. **Regulatory Frameworks:** Laws must update quickly to cover AI ethics, crypto/CBDC, cloud data residency, and open APIs safely.

---

### Q15. Propose a technology adoption strategy for an intelligent digital banking ecosystem.
1. **AI-Powered Customer Service and Fraud Detection:** Deploy multilingual AI chatbots for basic support and real-time ML fraud models on all card/MFS/web channels.
2. **Blockchain-Based Transaction Verification:** Pilot permissioned DLT for trade finance (LCs) and cross-border remittance verification to cut delays and disputes.
3. **Cloud and Edge Computing Infrastructure:** Use a **Hybrid Cloud** (Private Cloud for core banking DB, Public Cloud for web/analytics) and **Edge Computing** at ATMs/branches for instant local alerts.
4. **IoT-Based Banking and Physical Security:** Equip ATMs, vaults, and cash vans with IoT tamper/temperature/GPS sensors connected to central security dashboards.
5. **Big Data Analytics:** Build a Data Lakehouse with Apache Kafka and Spark to run real-time AML checks, credit scoring, and customer insights.
6. **Robotic Process Automation (RPA):** Automate repetitive back-office tasks (KYC verification, reconciliation, regulatory reports).
7. **Cybersecurity and Data Privacy:** Enforce Zero Trust, MFA, end-to-end encryption, SIEM, data anonymization, and regular VAPT tests.
8. **Regulatory Compliance and Operational Risk Management:** Align every new tech rollout with Bangladesh Bank guidelines, build RegTech reporting, train staff, and test Disaster Recovery plans regularly.
