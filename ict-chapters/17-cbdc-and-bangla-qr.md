# Chapter 17: Central Bank Digital Currency (CBDC)

> **Exam Style:** Simple, clear, and easy-to-remember points for Bangladesh Bank AD (ICT) Written Exam.

---

## A. Fundamental Concepts

### Q1. What is Central Bank Digital Currency (CBDC)? Explain its key characteristics, objectives, and differences from physical currency and commercial bank deposits.
**Definition:**  
**Central Bank Digital Currency (CBDC)** is the digital form of a country's official fiat currency, issued and backed directly by the **Central Bank** (e.g., Digital Taka by Bangladesh Bank). It is legal tender, just like paper cash.

**Key Characteristics:**
1. **Legal Tender:** Accepted everywhere by law for payments and debts.
2. **Central Bank Liability:** It is a direct claim on the Central Bank (risk-free), not on a private bank.
3. **1:1 Value:** 1 unit of CBDC always equals 1 unit of physical cash (e.g., 1 Digital Taka = 1 Paper Taka).
4. **Digital & Fast:** Enables instant, low-cost 24/7 digital payments.

**Main Objectives:**
- Promote financial inclusion for unbanked people.
- Reduce the high cost of printing, storing, and moving paper cash.
- Make domestic and cross-border payments faster and cheaper.
- Prevent money laundering and build a transparent digital economy.

**Differences:**

| Feature | CBDC | Physical Currency (Cash) | Commercial Bank Deposits |
|---|---|---|---|
| **Form** | Digital | Physical (notes/coins) | Digital ledger balance |
| **Issuer & Liability** | Central Bank (Zero default risk) | Central Bank (Zero default risk) | Commercial Bank (Has bank failure risk) |
| **Internet / Hardware** | Needs digital wallet/device (offline possible) | Works anywhere without tech | Needs bank account & network |
| **Traceability** | Traceable (privacy rules apply) | Fully anonymous | Fully recorded by bank |

---

### Q2. Differentiate between CBDC, Cryptocurrency, and Stablecoin.

| Feature | CBDC | Cryptocurrency (e.g., Bitcoin) | Stablecoin (e.g., USDT, USDC) |
|---|---|---|---|
| **Issuing Authority** | Central Bank (Government) | Decentralized network (no single owner) | Private companies |
| **Backing** | Backed by sovereign government & central bank reserves | Usually no physical/fiat backing | Backed by fiat reserves, bonds, or crypto |
| **Value Stability** | High stability (1:1 with national currency) | Very volatile (price changes rapidly) | Pegged to a currency (e.g., $1), but depends on issuer's reserves |
| **Legal Status** | Official Legal Tender | Often unregulated or banned as legal tender | Not legal tender; faces growing regulation |
| **Governance** | Centralized / Permissioned & Regulated | Decentralized & Permissionless | Private & Semi-regulated |

---

### Q3. Explain Retail CBDC and Wholesale CBDC with applications and benefits.
1. **Retail CBDC (General Purpose):**  
   Designed for **ordinary citizens and businesses** for everyday transactions (like buying groceries, paying bills, or sending money to friends).
   - *Applications:* Peer-to-peer (P2P) transfers, merchant QR payments, government subsidy/salary distribution.
   - *Benefits:* Financial inclusion, lower transaction fees, less dependence on cash, safer than holding money in weak institutions.

2. **Wholesale CBDC:**  
   Restricted to **banks and financial institutions** that hold reserve accounts at the Central Bank.
   - *Applications:* Interbank fund settlement, settling securities/bonds, and faster cross-border bank-to-bank transfers.
   - *Benefits:* Instant 24/7 settlement, lower settlement risk, reduced operational cost in interbank clearing.

---

### Q4. Differentiate between Account-Based CBDC and Token-Based CBDC.

| Feature | Account-Based CBDC | Token-Based CBDC |
|---|---|---|
| **How It Works** | Tied to a verified user account/identity | Stored as a cryptographic digital token (like digital cash) |
| **Authentication** | **"Who you are"** — verified via KYC, NID, password, or biometrics | **"What you know/hold"** — verified via private digital key/signature |
| **Privacy Level** | Lower privacy (centralized identity record) | Higher privacy (better for small cash-like payments) |
| **Operational Model** | Works like modern bank/MFS accounts | Works like physical banknotes in digital form; easier for offline use |

---

## B. Architecture and Technology

### Q5. Explain Direct, Indirect (Two-Tier), and Hybrid CBDC architectural models.
1. **Direct (One-Tier) Model:**  
   - *Central Bank's Role:* Issues CBDC, opens user wallets, handles KYC, and processes all retail transactions directly.
   - *Commercial Bank's Role:* Minimal or no role.  
   *(Limitation: Overloads the Central Bank with millions of customer requests.)*
2. **Indirect (Two-Tier) Model:**  
   - *Central Bank's Role:* Issues CBDC only to commercial banks/PSPs and settles wholesale transactions.
   - *Commercial Bank's Role:* Manages retail users, KYC, wallets, customer support, and retail payments.  
   *(Note: User claim is on the intermediary, similar to e-money.)*
3. **Hybrid (Two-Tier) Model (Most Popular):**  
   - *Central Bank's Role:* Issues CBDC (so it stays a **direct Central Bank liability**) and keeps the main ledger/backup of all retail balances.
   - *Commercial Bank's Role:* Handles user onboarding (KYC), wallets, and day-to-day retail payments.  
   *(Advantage: Combines Central Bank safety with commercial bank efficiency; if a commercial bank fails, users can quickly recover funds via the Central Bank.)*

---

### Q6. What is the role of DLT and Blockchain in CBDC? Is blockchain mandatory?
**Role of DLT / Blockchain:**  
- **Distributed Ledger Technology (DLT)** lets multiple authorized nodes (e.g., Central Bank and partner banks) share a synchronized, tamper-proof record of CBDC transactions.
- **Blockchain** (a type of DLT) stores transactions in linked, cryptographically signed blocks, helping prevent double spending, enabling smart contracts (programmable payments), and increasing resilience against single-point failure.

**Is Blockchain Mandatory? — No.**  
**Justification:**
- Many central banks (like China's e-CNY or traditional RTGS upgrades) use **centralized high-speed databases** or a mix of centralized core + permissioned DLT.
- Public blockchains are too slow for thousands of retail transactions per second (TPS) and use huge energy.
- Since a Central Bank is already a trusted central authority, it can achieve high speed, scalability, and privacy using either a centralized ledger or a permissioned DLT—blockchain is an **option, not a requirement**.

---

### Q7. Discuss the technological infrastructure required to implement a CBDC system.
1. **Digital Wallets:** Mobile apps, web portals, or hardware cards/USSD tools (for feature phones) where users store, send, and receive CBDC.
2. **Payment Gateways & Switches:** Connect merchants, banks, MFS apps, and POS/QR terminals to route CBDC payments smoothly in real time.
3. **Identity Verification (e-KYC / Digital ID):** Links wallets with National ID (NID), biometrics, or phone numbers to verify users quickly and securely.
4. **Cryptography Infrastructure:** Uses encryption, hashing, and Public Key Infrastructure (PKI) to sign transactions and protect wallet keys.
5. **Core Settlement Engine:** The central high-speed ledger (centralized or permissioned DLT) managed by the Central Bank that updates balances and guarantees instant finality.

---

### Q8. Explain how Cryptography, Digital Signatures, and PKI secure CBDC transactions.
- **Cryptography:** Scrambles transaction data and wallet information using strong algorithms (e.g., AES, SHA-256) so attackers cannot read or modify payment details.
- **Public Key Infrastructure (PKI):** A framework of Certificate Authorities (CAs) that issues digital certificates to verify that a public key truly belongs to a bank, merchant, or user.
- **Digital Signatures:** When a user sends CBDC, they sign the transaction with their **private key**. The receiver/system verifies it with the sender's **public key**.

**Role in Authentication and Integrity:**
- **Authentication:** Proves the transaction truly came from the rightful wallet owner.
- **Integrity:** Ensures the amount and receiver address were not changed during transmission.
- **Non-Repudiation:** The sender cannot later deny making the payment.

---

### Q9 (Part B). Explain Bangla QR and its technology, working procedure, advantages, disadvantages, and user benefits.
**What is Bangla QR?**  
**Bangla QR** is Bangladesh Bank's unified, national QR code payment standard (based on the global **EMVCo QR** specification) that allows customers to pay at any merchant using **any bank app or MFS app** (like bKash, Nagad, Rocket, or bank apps) by scanning a single QR code.

**Working Procedure:**
1. The merchant displays one **Bangla QR** sticker (static or dynamic QR containing merchant ID and bank/MFS info).
2. The customer opens their preferred Bank or MFS app and scans the QR code.
3. The customer enters the bill amount (or it loads automatically in dynamic QR) and confirms with PIN/OTP/biometrics.
4. The payment switch (**NPSB — National Payment Switch Bangladesh**) routes the request between the customer's bank/MFS and the merchant's bank/MFS.
5. Both customer and merchant receive instant confirmation.

**Advantages:**
- One QR works for all apps (interoperability).
- Very low setup cost for small shops (no expensive POS machine needed).
- Fast, cashless, and contactless payments.

**Disadvantages:**
- Requires smartphone, camera, and internet connection for QR scanning.
- Risk of fake QR stickers (QR tampering) if merchants don't check them.
- Lower adoption among non-tech-savvy or feature-phone users.

**How Users Benefit:**  
Users don't need to carry cash, cards, or maintain balances in multiple apps—they can pay any shop from the single bank or MFS app they already use.

---

## C. Security, Privacy and Regulatory Issues

### Q9 (Part C). Discuss the major cybersecurity challenges in CBDC implementation.
1. **Cyberattacks (DDoS & Hacking):** Because CBDC is national critical infrastructure, hackers may try DDoS attacks to shut down payment servers or breach central ledgers.
2. **Identity Theft:** Attackers may steal NID details, SIM cards, or login credentials to open fake wallets or hijack real ones.
3. **Double Spending:** Hackers might try to spend the same digital CBDC token twice—especially during **offline transactions** before systems sync.
4. **Wallet Compromise:** Malware, phishing links, or lost/stolen phones can expose private keys and drain user funds.
5. **System Failures:** Software bugs, hardware crashes, or network outages can halt nationwide payments if strong backup and failover systems are missing.

---

### Q10. How can CBDC balance user privacy with AML and KYC requirements?
CBDC cannot be 100% anonymous (or criminals would use it for money laundering), nor completely open (or citizens lose privacy). Possible approaches:
1. **Tiered KYC (Risk-Based Limits):**
   - *Low-tier wallets:* Require minimal KYC (e.g., just a verified phone number) with high privacy, but have strict daily/monthly transaction limits.
   - *Full-tier wallets:* Require full NID/biometric KYC for larger transactions and business use.
2. **Separation of Data:** The Central Bank processes anonymous cryptographic transactions, while **commercial banks/PSPs** hold user identity (KYC) data separately.
3. **Privacy-Enhancing Technologies (PETs):** Techniques like **Zero-Knowledge Proofs (ZKP)** let systems prove a transaction is valid and within legal limits without revealing the user's personal details publicly.
4. **Legal Access Only:** Identity data is encrypted and only shared with law enforcement or financial intelligence units (like BFIU) under strict legal warrants for AML/CFT checks.

---

### Q11. Discuss the potential impact of CBDC on commercial banks, monetary policy, financial stability, and financial inclusion.
1. **Commercial Banks:** If too many people move savings from bank accounts into CBDC wallets (*bank disintermediation*), commercial banks may lose low-cost deposits and have less money to give as loans. *(Fix: put holding limits on CBDC or pay zero interest on it.)*
2. **Monetary Policy:** Central banks gain real-time data on money flow and can pass interest rate changes or government stimulus directly to citizens more effectively.
3. **Financial Stability:** During a banking crisis, people might rush to convert bank deposits into safe CBDC within seconds (*digital bank runs*). Limits and tiered rules are needed to prevent this.
4. **Financial Inclusion:** People without traditional bank accounts can easily get a basic CBDC wallet via phone/USSD, bringing millions into the formal financial system at low cost.

---

## D. Bangladesh and Practical Applications

### Q12. Discuss the potential benefits and challenges of introducing CBDC in Bangladesh.
**Benefits:**
- **Saves Cash Costs:** Cuts billions of Taka spent yearly on printing, transporting, and replacing torn paper notes.
- **Boosts Financial Inclusion:** Reaches rural and unbanked citizens alongside existing MFS networks.
- **Faster Remittances & Payments:** Makes cross-border remittances from expatriates cheaper and faster, and connects banks, MFS, and government payments cleanly.
- **Reduces Corruption & Tax Evasion:** Digital trails make government subsidies (social safety nets) transparent and reduce illegal cash transactions.

**Challenges:**
- **Digital Infrastructure Gaps:** Slow/unstable internet and low smartphone ownership in remote villages.
- **Digital Literacy & Trust:** Many people prefer physical cash and fear online fraud.
- **Cybersecurity Risks:** Protecting a national payment ledger from advanced hackers requires huge investment and skilled experts.
- **Impact on Banks & MFS:** Designing CBDC so it works *with* banks and MFS (bKash/Nagad) instead of hurting their deposits or business.

---

### Q13. Differentiate between CBDC and existing digital payment systems (MFS, Internet Banking, Cards).

| Feature | CBDC | MFS (bKash, Nagad) | Internet Banking | Card Payments (Visa/Mastercard) |
|---|---|---|---|---|
| **Issuer / Liability** | Central Bank (Risk-free) | Private MFS / Partner Bank | Commercial Bank | Commercial Bank + Card Network |
| **Legal Tender** | Yes, direct official currency | No (it is e-money backed by bank trust funds) | No (claim on bank deposit) | No (payment tool for bank funds/credit) |
| **Interoperability** | Built-in across all banks & wallets | Often needs external switches (like NPSB) | Works via BEFTN / NPSB / RTGS | Works via card networks & POS switches |
| **Settlement** | Instant central finality | Instant in-app; bank settlement takes time | Instant (NPSB/RTGS) or batch (BEFTN) | Clearing/settlement takes 1–3 days |
| **Cost** | Very low or zero for retail users | Cash-out & merchant fees apply | Usually low/free | Merchant fees (MDR) & annual card fees |

---

### Q14. Explain offline CBDC payments, how they work securely, and their risks.
**Concept:**  
**Offline CBDC** allows users to send and receive digital currency even when there is **no internet connection** (e.g., in remote areas, during floods, or power/network outages).

**How It Works Safely:**
1. **Secure Hardware Element:** Funds are stored inside a tamper-proof chip on a smartphone (Trusted Execution Environment / Secure Element) or a smart card.
2. **Short-Range Communication:** Devices exchange signed digital tokens directly via **NFC, Bluetooth, or USSD/SMS**.
3. **Cryptographic Limits:** Hardware signs each transfer using stored keys and enforces offline limits (e.g., max Taka per transfer or max number of offline transfers before syncing online).
4. **Sync Later:** Once either device gets internet again, transactions automatically sync with the central ledger.

**Associated Risks:**
- **Double Spending:** Without live internet checks, an attacker might try to copy or spend the same offline balance twice before syncing.
- **Hardware Tampering:** Sophisticated attackers may try to crack the smart card or phone chip.
- **Lost/Stolen Device:** Since offline balances act like cash on the device, losing the phone/card means losing the offline money stored on it.

---

### Q15. Propose an implementation framework for Bangladesh Bank to introduce a Retail CBDC ("Digital Taka").
1. **CBDC Architecture and Operating Model:**
   - Adopt a **Hybrid Two-Tier Model**: Bangladesh Bank issues Digital Taka and keeps the core backup ledger (so it remains a direct Central Bank liability), while commercial banks and licensed MFS/PSPs manage customer onboarding and retail services.
2. **Digital Wallet and User Authentication:**
   - Provide mobile app wallets (with **Bangla QR** built in) plus **USSD/Smart Card** support for feature-phone users.
   - Use **Tiered e-KYC** linked with NID/Porichoy and phone verification, secured by PIN, biometrics, and MFA.
3. **Transaction Processing and Settlement:**
   - Use a high-throughput core ledger (centralized or permissioned DLT) capable of thousands of transactions per second with instant settlement, plus secure hardware-based **offline payment** limits for rural/disaster use.
4. **Cybersecurity and Data Privacy:**
   - Enforce end-to-end encryption (TLS 1.3, AES-256), PKI digital signatures, HSMs (Hardware Security Modules) for key storage, 24/7 SIEM monitoring, and regular VAPT testing.
   - Separate identity data (kept at banks) from transaction logs to protect user privacy while supporting BFIU AML checks.
5. **Commercial Bank Integration:**
   - Connect all commercial banks and MFS providers via open **APIs** and **NPSB**, allowing easy 1:1 conversion between bank deposits/MFS and Digital Taka, with holding caps to protect bank deposits.
6. **Regulatory Compliance and Financial Inclusion:**
   - Update payment laws to recognize Digital Taka as legal tender, enforce AML/CFT monitoring, keep retail P2P transfers free/low-cost, and use agent banking points for rural onboarding.
7. **Disaster Recovery and Operational Resilience:**
   - Deploy a Tier IV Primary Data Centre and an Active-Active remote DR site in a different geographic zone with near-zero RPO/RTO, encrypted backups, and regular failover drills.
