# Chapter 15: Big Data

> **Exam Style:** Simple, clear, and easy-to-remember points for Bangladesh Bank AD (ICT) Written Exam.

---

## A. Fundamental Concepts

### Q1. What is Big Data? Explain the 5 Vs with real-life examples.
**Definition:**  
**Big Data** refers to extremely large, fast-growing, and complex datasets that traditional databases and software cannot store, process, or analyze easily.

**The 5 Vs of Big Data:**
1. **Volume (Size):** Massive amounts of data (terabytes to petabytes).  
   *Example:* Millions of daily bank transactions, ATM logs, and social media posts.
2. **Velocity (Speed):** The high speed at which data is created and needs to be processed.  
   *Example:* Detecting credit card fraud within milliseconds while a swipe happens.
3. **Variety (Types):** Data coming in many formats—tables, text, images, videos, JSON, and sensor logs.  
   *Example:* A bank receives structured transaction tables, scanned NID images, and customer chat messages.
4. **Veracity (Accuracy/Trustworthiness):** The quality, cleanliness, and reliability of data (removing noise, duplicates, or errors).  
   *Example:* Cleaning wrong phone numbers or incomplete KYC entries before running analytics.
5. **Value (Usefulness):** Turning raw data into useful business insights and profit.  
   *Example:* Using transaction history to recommend personalized loans or stop fraud.

---

### Q2. Differentiate between Traditional Data Processing and Big Data Processing. Why are conventional databases unsuitable?

| Feature | Traditional Data Processing | Big Data Processing |
|---|---|---|
| **Data Volume** | Megabytes to Gigabytes | Terabytes to Petabytes / Exabytes |
| **Data Type** | Mostly Structured (tables, rows, columns) | Structured, Semi-Structured, and Unstructured |
| **Architecture** | Centralized (single powerful server — vertical scaling) | Distributed (cluster of many normal servers — horizontal scaling) |
| **Schema** | Schema-on-write (fixed structure before saving) | Schema-on-read (flexible; structure applied when reading) |
| **Processing Speed** | Slower for huge datasets | Very fast using parallel processing (Hadoop, Spark) |

**Why Conventional Databases (RDBMS) Are Unsuitable:**
- They struggle to scale across hundreds of cheap servers (*horizontal scaling* is hard).
- They cannot easily store unstructured files like videos, voice recordings, and raw clickstreams.
- Querying billions of rows on a single server becomes extremely slow and expensive.

---

### Q3. Explain Structured, Semi-Structured, and Unstructured Data with examples and processing methods.
1. **Structured Data:** Organized neatly into rows and columns with a fixed schema.  
   - *Examples:* Bank account tables, transaction records, Excel sheets.
   - *Processing:* Stored in RDBMS/Data Warehouses and processed with SQL or Hive/Spark SQL.
2. **Semi-Structured Data:** Does not sit in strict tables, but uses tags or keys to organize elements.  
   - *Examples:* JSON API logs, XML files, emails with headers.
   - *Processing:* Stored in NoSQL databases (e.g., MongoDB) or Data Lakes and parsed using Spark/Python.
3. **Unstructured Data:** Has no predefined format or structure.  
   - *Examples:* CCTV video footage, call-centre voice recordings, PDF documents, social media posts.
   - *Processing:* Stored in distributed file systems (HDFS / Cloud Object Storage) and analyzed using AI, Machine Learning, and Natural Language Processing (NLP).

---

## B. Big Data Technologies and Architecture

### Q4. What is Hadoop? Explain its architecture and major components.
**Definition:**  
**Apache Hadoop** is an open-source framework that allows storing and processing massive Big Data datasets across clusters of ordinary computers using simple programming models.

**Architecture (Master–Worker) & Four Core Components:**
1. **HDFS (Hadoop Distributed File System):** The storage layer that splits huge files into blocks and distributes them across many machines with copies for safety.
2. **YARN (Yet Another Resource Negotiator):** The cluster manager that schedules tasks and allocates CPU and RAM to running jobs.
3. **MapReduce:** The distributed processing engine that processes big datasets in parallel (*Map* then *Reduce*).
4. **Hadoop Common:** The shared Java libraries, utilities, and OS tools needed by all other Hadoop modules.

---

### Q5. What is HDFS? Explain NameNode, DataNode, Secondary NameNode, and fault tolerance.
**HDFS (Hadoop Distributed File System)** is Hadoop's primary storage system designed to store very large files reliably across multiple commodity servers.

**Architecture Components:**
1. **NameNode (Master):** Stores the metadata (file names, folder structure, block locations—*not* the actual file data) and manages client access.
2. **DataNode (Worker):** Stores the actual data blocks on local disks and handles read/write requests from users. Sends regular "heartbeats" to the NameNode.
3. **Secondary NameNode:** Periodically merges the NameNode's edit logs with the file system image (`FsImage`) to keep backups clean and reduce restart time (note: it is a checkpoint helper, not an instant hot standby).

**How HDFS Provides Fault Tolerance and Reliability:**
- **Data Replication:** Every file is split into blocks (typically 128 MB), and each block is copied (default **replication factor = 3**) across different DataNodes and racks.
- **Heartbeat & Re-replication:** If a DataNode stops sending heartbeats, the NameNode marks it dead and automatically copies its blocks from surviving replicas to healthy DataNodes.

---

### Q6. Explain the MapReduce programming model with an example.
**MapReduce** is a programming model for processing huge datasets in parallel across a cluster in two main steps: **Map** and **Reduce**.

**Example (Counting Words in Documents):** Suppose Input = `"bank data bank"` and `"data safe"`.
1. **Map Phase:** Splits data into chunks and converts each chunk into `(key, value)` pairs.  
   *Output:* `("bank", 1), ("data", 1), ("bank", 1)` and `("data", 1), ("safe", 1)`.
2. **Shuffle & Sort Phase:** Automatically groups and sorts all values with the same key together and sends them to reducers.  
   *Output:* `("bank", [1, 1])`, `("data", [1, 1])`, `("safe", [1])`.
3. **Reduce Phase:** Combines/aggregates the grouped values for each key to produce the final answer.  
   *Final Output:* `("bank", 2), ("data", 2), ("safe", 1)`.

---

### Q7. What is Apache Spark? Explain its architecture and compare it with Hadoop MapReduce.
**Definition:**  
**Apache Spark** is an ultra-fast, open-source distributed data processing engine built for large-scale Big Data analytics, real-time streaming, and machine learning.

**Architecture & Major Components:**
- **Spark Core:** Handles basic scheduling, memory management, fault recovery, and **RDDs** (Resilient Distributed Datasets). Uses a **Driver Program** (Cluster Manager) and **Executors** (Worker nodes).
- **Spark SQL:** Runs SQL queries on structured data.
- **Spark Streaming:** Processes live real-time data streams.
- **MLlib:** Built-in Machine Learning library.
- **GraphX:** Graph and network analysis engine.

**MapReduce vs Apache Spark:**

| Feature | Hadoop MapReduce | Apache Spark |
|---|---|---|
| **Processing Mode** | Disk-based (reads/writes to HDFS between steps) | **In-Memory** (keeps intermediate data in RAM) |
| **Speed** | Slower | **Up to 10x–100x faster** |
| **Use Cases** | Large offline batch jobs only | Batch, real-time streaming, SQL, and Machine Learning |
| **Ease of Use** | Harder; requires writing verbose Java code | Easier; supports Python, Scala, Java, R, and SQL |

---

### Q8. What is NoSQL? Explain its 4 major types and differentiate between SQL and NoSQL.
**NoSQL ("Not Only SQL")** refers to non-relational databases designed to store large volumes of unstructured, semi-structured, and fast-changing data across distributed servers.

**Four Major Types:**
1. **Key-Value Databases:** Stores data as simple key-value pairs; super fast for caching and sessions. *(Examples: Redis, Amazon DynamoDB)*
2. **Document Databases:** Stores data as flexible JSON/BSON documents. *(Examples: MongoDB, CouchDB)*
3. **Column-Family Databases:** Stores data in columns instead of rows; ideal for massive write-heavy workloads. *(Examples: Apache Cassandra, HBase)*
4. **Graph Databases:** Stores entities (nodes) and relationships (edges); great for fraud rings and social networks. *(Examples: Neo4j)*

**SQL vs NoSQL:**

| Feature | SQL (Relational) | NoSQL (Non-Relational) |
|---|---|---|
| **Data Structure** | Fixed tables (rows & columns) | Flexible (documents, key-value, graphs, columns) |
| **Schema** | Rigid, predefined schema | Dynamic schema |
| **Scaling** | Mostly Vertical (bigger server) | Mostly Horizontal (add more servers) |
| **Transactions** | Strong ACID compliance | Mostly BASE (eventual consistency; though modern NoSQL adds ACID) |
| **Best For** | Core banking ledgers, accounting | Real-time analytics, logs, catalogs, social/fraud graphs |

---

### Q9. Explain Distributed Computing and Parallel Processing.
- **Distributed Computing:** Breaking a large problem or dataset into pieces and running them across **multiple separate computers (nodes)** connected over a network, working together as one system.
- **Parallel Processing:** Executing **multiple tasks or calculations at the exact same time** using multiple CPU cores or machines.

**How They Help Process Large Datasets Efficiently:**  
Instead of one server taking 10 hours to scan 10 TB of bank logs, distributed parallel processing splits the 10 TB across 100 servers, and each server scans 100 GB at the same time—finishing in minutes, while also providing fault tolerance if one machine fails.

---

## C. Data Analytics and Processing

### Q10. Differentiate between Batch Processing and Stream Processing with banking applications.

| Feature | Batch Processing | Stream Processing |
|---|---|---|
| **How It Works** | Collects data over time and processes it together in scheduled groups | Processes each piece of data **continuously in real time** as it arrives |
| **Latency (Delay)** | Minutes to hours | Milliseconds to seconds |
| **Tools** | Hadoop MapReduce, Apache Spark Batch | Apache Kafka, Apache Flink, Spark Streaming |

**Applications in Banking:**
- **Batch Processing:** End-of-day branch settlement, monthly customer statements, yearly tax/audit reports, credit scoring updates.
- **Stream Processing:** **Real-time fraud detection** (blocking a suspicious card/MFS transfer instantly), live transaction monitoring, and instant AML alerts.

---

### Q11. What is a Data Warehouse? Differentiate between Data Warehouse, Data Lake, and Data Lakehouse.
**Data Warehouse:**  
A centralized repository that stores **cleaned, structured historical data** from multiple business systems specifically organized for reporting and Business Intelligence (BI).

| Feature | Data Warehouse | Data Lake | Data Lakehouse |
|---|---|---|---|
| **Data Type** | Structured & processed data only | Raw data (Structured, Semi-Structured, Unstructured) | All data types (combines both) |
| **Schema** | Schema-on-write (defined upfront) | Schema-on-read (flexible) | Supports both ACID tables + flexible raw data |
| **Cost** | Higher storage cost | Low storage cost (e.g., S3, HDFS) | Cost-effective |
| **Users & BI Use** | Business analysts, SQL dashboards, executive reports | Data scientists, Machine Learning, AI | Both BI analysts and Data scientists on one platform |

---

### Q12. Explain ETL vs ELT and how ETL is used in Big Data.
**ETL (Extract, Transform, Load)** is a data integration pipeline:
1. **Extract:** Pulls raw data from different sources (core banking DB, MFS logs, CRM, Excel).
2. **Transform:** Cleans errors, removes duplicates, formats dates/currencies, masks sensitive fields, and applies business rules.
3. **Load:** Saves the clean, ready data into a Data Warehouse or analytics database.

**Use in Big Data:** Prepares messy multi-source data so dashboards and AI models give accurate results.

**ETL vs ELT:**

| Feature | ETL (Extract → Transform → Load) | ELT (Extract → Load → Transform) |
|---|---|---|
| **Order** | Data is cleaned on a separate server *before* loading | Raw data is loaded directly into the Data Lake/Cloud first, then transformed inside it |
| **Best For** | Traditional Data Warehouses, structured data | Modern Cloud & Big Data platforms (Snowflake, BigQuery, Spark) |
| **Speed for Raw Data** | Slower upfront load | Faster ingestion of massive raw datasets |

---

## D. Security and Practical Applications

### Q13. Discuss security and privacy challenges in Big Data.
Big Data platforms hold huge volumes of sensitive personal and financial records across many distributed nodes, making them prime targets for attackers.

**Key Protection Measures:**
1. **Data Encryption:** Encrypt raw files in Data Lakes/HDFS (at rest) and encrypt traffic between cluster nodes (TLS in transit).
2. **Access Control:** Enforce strict RBAC/ABAC and Kerberos authentication so analysts can only see the datasets needed for their work.
3. **Anonymization & Masking:** Remove or mask personal identifiers (Name, NID, Phone, Account No.) before sharing data with data scientists or AI teams.
4. **Data Governance:** Set clear policies on who owns the data, how long it is kept, audit logging, and compliance with privacy laws.

---

### Q14. Explain the role of Big Data Analytics in the banking and financial sector.
1. **Fraud Detection:** Analyzes live card, ATM, and MFS transactions against normal user habits to block stolen cards or account takeovers within milliseconds.
2. **Credit Risk Assessment:** Evaluates loan applicants using not just bank history, but also MFS usage, utility bill regularity, and behavioral data to score risk accurately.
3. **Customer Segmentation:** Groups customers by income, spending habits, and life stage so banks can design targeted savings or loan products.
4. **Anti-Money Laundering (AML):** Scans millions of transfers and graphs to catch hidden networks, layering, and suspicious cash structuring for BFIU compliance.
5. **Personalized Banking Services:** Powers smart app recommendations (e.g., tailored credit card offers, automatic savings tips, and 24/7 AI chatbots).

---

### Q15. Propose a Big Data Analytics Platform architecture for a commercial bank analyzing millions of daily transactions.
1. **Data Collection from Multiple Channels:**
   - Capture live streams from ATM, POS, Mobile Banking, Internet Banking, and Card Switches using **Apache Kafka**, and pull batch records from Core Banking (CBS) and CRM via APIs/connectors.
2. **Distributed Storage and Processing:**
   - Store raw and processed data in a scalable **Data Lakehouse** built on distributed object storage / **HDFS**, powered by **Apache Spark** clusters for distributed parallel processing.
3. **Batch and Real-Time Analytics:**
   - *Real-Time Layer (Speed Layer):* **Spark Streaming / Apache Flink** reads Kafka events in milliseconds for live fraud checks and alerts.
   - *Batch Layer:* Scheduled **Spark Batch** jobs calculate daily reconciliations, customer profiles, and risk scores.
4. **Data Integration and Transformation:**
   - Use **ELT / ETL pipelines** to clean, deduplicate, standardize currencies/timestamps, and join customer profiles with transaction logs.
5. **Fraud Detection Using Machine Learning:**
   - Train ML models (e.g., anomaly detection and classification in **Spark MLlib / Python**) on historical fraud cases and deploy them to score every incoming transaction in real time.
6. **Data Security, Privacy, and Access Control:**
   - Apply TLS 1.3 encryption in transit, AES-256 at rest, data masking/anonymization for analytics teams, RBAC + MFA, and centralized SIEM audit logging.
7. **Reporting and Business Intelligence:**
   - Feed curated tables into a **Data Warehouse** connected to BI dashboards (Power BI / Tableau / Superset) for management reports, regulatory BFIU/Bangladesh Bank filings, and risk teams.
