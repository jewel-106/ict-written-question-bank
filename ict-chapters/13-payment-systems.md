# Chapter 13: Payment Systems

> **Exam Style:** Simple, clear, and easy-to-remember points for Bangladesh Bank AD (ICT) Written Exam.

---

## A. Fundamental Concepts

### Q1. What is a Payment System? Explain its components, participants, functions, and Retail vs Wholesale systems.
**Definition:**  
A **Payment System** is the complete set of rules, instruments, institutions, and technical networks used to transfer money between buyers, sellers, and banks safely and reliably.

**Major Components:** Payment instruments (cash, cards, MFS, checks), processing networks/switches, clearing & settlement rules, and legal/regulatory oversight.  
**Participants:** Central Bank (settlement & regulator), Commercial Banks, Payment Service Providers (MFS/PSPs), Merchants, and Consumers.  
**Functions:** Authorization, Clearing (exchanging payment data), and Settlement (final transfer of funds).

**Retail vs Wholesale Payment Systems:**

| Feature | Retail Payment Systems | Wholesale Payment Systems |
|---|---|---|
| **Users** | Ordinary individuals and businesses | Banks, central banks, large corporations |
| **Transaction Volume & Value** | Very high volume, small-to-medium value | Low volume, very high value |
| **Examples** | Cards, MFS, BEFTN, NPSB, Bangla QR, cheques | **RTGS** (Real-Time Gross Settlement), interbank clearing |

---

### Q2. Explain the differences between RTGS, ACH, and EFT.

| Feature | RTGS (Real-Time Gross Settlement) | ACH (Automated Clearing House) | EFT (Electronic Funds Transfer) |
|---|---|---|---|
| **How It Works** | Settles each high-value payment individually and instantly in real time | Collects batches of checks/payments electronically and nets them at set times | Direct bank-to-bank electronic credit/debit (e.g., **BEFTN**) |
| **Settlement Type** | **Gross** (one-by-one, immediate) | **Net** (batch clearing) | **Batch** (multilateral net settlement) |
| **Speed** | Instant (seconds/minutes) | Same day or next business day | Typically same day / within 24 hours |
| **Applications** | Large corporate payments, interbank & urgent transfers (usually high minimum amount) | Electronic check clearing (like **BACPS** in Bangladesh) | Salaries, pensions, utility bills, vendor payments, dividends |

---

### Q3. Differentiate between Gross Settlement and Net Settlement. Explain RTGS advantages and limitations.
- **Gross Settlement:** Every transaction is settled **individually in full** on a one-to-one basis without combining it with other payments.
- **Net Settlement:** Many transactions between banks over a period are **summed up and offset** against each other, and only the final **net difference** is transferred at set intervals.

**RTGS Advantages:**
- **Zero Settlement Risk:** Final and irrevocable immediately once processed.
- **Speed:** Essential for urgent, high-value corporate and interbank transactions.
- **Transparency:** Real-time tracking of bank liquidity.

**RTGS Limitations:**
- **High Liquidity Requirement:** Banks must keep enough reserve funds at the Central Bank at all times because transactions are not netted.
- **Higher Cost & Setup:** Expensive infrastructure; not suitable for very small retail purchases.

---

### Q4. Explain the role of Bangladesh Bank in regulating and supervising the national payment system.
Bangladesh Bank acts as the **regulator, overseer, and operator** of the country's payment infrastructure:
1. **Policy & Licensing:** Issues rules and licenses for banks, MFS (bKash/Nagad), PSPs, and PSOs (under the Payment and Settlement Systems Act).
2. **Operating Core Systems:** Runs **RTGS, BACPS, BEFTN, NPSB, and Bangla QR** to keep interbank payments smooth.
3. **Risk & Security Oversight:** Sets cybersecurity, PCI DSS, e-KYC, and fraud-prevention standards.
4. **Consumer Protection:** Protects customer funds (e.g., MFS trust accounts) and sets clear rules for dispute resolution and transaction limits.

**Importance:** Strong regulations ensure public trust, prevent systemic banking crashes, stop money laundering, and enforce fair interoperability.

---

## B. Digital Payment Technologies

### Q5. What is a Payment Gateway? Explain its architecture and differentiate Gateway, Processor, and Switch.
**Payment Gateway:**  
A **Payment Gateway** is a secure software service that captures payment details (card, MFS, bank) from a merchant's website or app, encrypts them, and passes them safely for approval.

**Transaction Processing Mechanism:**
Customer clicks Pay → Gateway encrypts data and routes to Processor/Switch → Card Network/Issuer Bank checks balance & 3-D Secure OTP → Approval or Decline returns via Gateway to Merchant & Customer in seconds.

**Differences:**

| Role | Payment Gateway | Payment Processor | Payment Switch |
|---|---|---|---|
| **Job** | **Front-end bridge** between merchant website/app and payment network | **Executes the transaction** (talks to issuing & acquiring banks, handles clearing) | **Central traffic router** connecting multiple banks, ATMs, POS, and MFS networks |
| **Example** | SSLCommerz, Stripe Checkout | Card/Acquiring Processor | **NPSB**, VisaNet, Mastercard Network |

---

### Q6. Explain the working mechanism, advantages, limitations, and security of POS, ATM, and QR Code payments.
1. **POS (Point of Sale):** A merchant terminal reads a debit/credit card (EMV chip, NFC tap, or magnetic stripe), asks for PIN, and sends an encrypted request through the acquiring bank/switch to the cardholder's bank for instant approval.
   - *Pros:* Widely trusted, supports cards/contactless. *Cons:* Hardware & maintenance cost, network dependency. *Security:* EMV chip, PCI DSS, P2PE encryption, PIN entry.
2. **ATM (Automated Teller Machine):** Connects via secure leased line/VPN to the bank switch (**NPSB**); verifies card + PIN to dispense cash or check balance.
   - *Pros:* 24/7 cash access. *Cons:* Skimming/physical theft risk, cash refilling cost. *Security:* CCTV, anti-skimming sensors, encrypted PIN pad, EMV chip.
3. **QR Code Payments:** Customer scans a merchant's static or dynamic QR code (**Bangla QR**) via mobile app, enters PIN/OTP, and settles instantly.
   - *Pros:* Very cheap (just a printed sticker), fast, contactless. *Cons:* Needs smartphone/internet, fake sticker risk. *Security:* Dynamic QR, signed EMVCo payload, app MFA, instant SMS alerts.

---

### Q7. What is an Interoperable Payment System? How does it work across banks and MFS?
**Definition:**  
An **Interoperable Payment System** allows customers of **different banks, MFS providers, and PSPs** to send and receive money with each other smoothly without needing accounts on the same platform.

**How It Works:**  
A central payment switch (like **NPSB** or **Binimoy** in Bangladesh) uses common technical standards (APIs, ISO 20022, EMVCo QR). When a Bank A user sends money to an MFS B user, the switch validates both accounts in real time, debits Bank A, credits MFS B immediately, and settles the net balance between institutions through their central bank settlement accounts.

---

### Q8. Explain a Card Payment System, its participants, and Debit vs Credit vs Prepaid cards.
**Participants:**
1. **Cardholder:** The customer making the purchase.
2. **Merchant:** The seller accepting the card.
3. **Issuing Bank:** The bank that issues the card to the customer and holds their account/credit line.
4. **Acquiring Bank:** The merchant's bank that provides the POS/gateway and settles funds into the merchant's account.
5. **Card Network:** The global/local routing network connecting issuing and acquiring banks (e.g., Visa, Mastercard, TakaPay, Amex).

**Card Types:**

| Feature | Debit Card | Credit Card | Prepaid Card |
|---|---|---|---|
| **Source of Money** | Linked directly to user's **bank account** | Borrowed from a **bank credit limit** (paid monthly) | **Pre-loaded cash balance** on the card |
| **Debt / Interest** | No debt or interest | Interest charged if bill is not paid on time | No debt, no bank account needed |
| **Risk** | Spend limited to account balance | Risk of overspending | Limited to loaded amount (safe for travel/gifts) |

---

### Q9. What is SWIFT? Differentiate between SWIFT messaging and actual fund settlement.
**SWIFT (Society for Worldwide Interbank Financial Telecommunication):**  
SWIFT is a secure global messaging network used by over 11,000 banks worldwide to send standardized payment instructions (like MT103 or ISO 20022 messages) using unique **BIC/SWIFT codes**.

**SWIFT Messaging vs Actual Fund Settlement:**
- **SWIFT Messaging:** SWIFT **only sends the secure instruction/message** ("Bank A asks Bank B to pay $1,000 to Customer X"). SWIFT never holds or moves actual money.
- **Actual Fund Settlement:** The real money moves through **Correspondent Banking relationships** (Nostro/Vostro accounts held by banks with each other) or national settlement systems (like Fedwire / RTGS).

---

## C. Security and Risk Management

### Q10. Discuss major security threats in electronic payment systems and preventive measures.
1. **Card Skimming:** Placing hidden devices on ATMs/POS to copy magnetic stripe data and PINs. *(Fix: Use EMV chip cards, anti-skimming hardware, PIN shields.)*
2. **Phishing:** Fake emails/SMS/sites stealing card details, PINs, or OTPs. *(Fix: Customer education, anti-phishing monitoring, transaction alerts.)*
3. **Transaction Fraud:** Unauthorized online purchases using stolen card numbers. *(Fix: 3-D Secure OTP, AI fraud scoring, geo-location checks.)*
4. **Identity Theft:** Using stolen NID/personal data to open cards or MFS accounts. *(Fix: Biometric e-KYC, strict identity verification.)*
5. **Man-in-the-Middle (MITM) Attacks:** Intercepting payment traffic on insecure networks. *(Fix: Strong TLS 1.3 encryption and certificate pinning.)*

---

### Q11. What is PCI DSS? Explain its objectives and importance.
**Definition:**  
**PCI DSS (Payment Card Industry Data Security Standard)** is a global set of security rules created by major card brands (Visa, Mastercard, Amex, etc.) that every organization storing, processing, or transmitting cardholder data must follow.

**Main Objectives:**
- Build and maintain a secure network (firewalls, no default passwords).
- Protect stored cardholder data (encryption, never store CVV/PIN).
- Maintain vulnerability management (antivirus, security patches).
- Enforce strong access control (Least Privilege, MFA).
- Regularly monitor networks and test security (logs, VAPT).

**Importance:** Prevents card data breaches, reduces payment fraud, protects bank reputation, and avoids heavy regulatory fines.

---

### Q12. Explain encryption, tokenization, digital signatures, MFA, and 3-D Secure in payment security.
1. **Encryption:** Scrambles card numbers and payment messages (TLS in transit, AES-256 at rest) so hackers cannot read intercepted data.
2. **Tokenization:** Replaces sensitive card numbers (PAN) with a meaningless random **token** for storage or mobile wallets—so even if a merchant database is leaked, real card numbers stay safe.
3. **Digital Signatures:** Proves that a payment instruction truly came from an authorized bank/system and was not altered on the way.
4. **Multi-Factor Authentication (MFA):** Requires 2+ proofs (e.g., Password + OTP or Fingerprint) so a stolen password alone is not enough.
5. **3-D Secure (3DS):** An extra security layer for online card payments (e.g., Verified by Visa / Mastercard ID Check) that verifies the buyer via OTP or bank-app approval before completing checkout.

---

## D. Bangladesh Perspective and Practical Applications

### Q13. Discuss major digital payment systems in Bangladesh: BEFTN, NPSB, RTGS, and Bangla QR.
1. **BEFTN (Bangladesh Electronic Funds Transfer Network):** Paperless batch clearing system for direct bank-to-bank credits and debits (salaries, pensions, utility bills, vendor payments).
2. **NPSB (National Payment Switch Bangladesh):** Connects banks, ATMs, POS, internet banking, and MFS for **real-time retail interoperability** across Bangladesh.
3. **RTGS (Real-Time Gross Settlement):** Settles high-value, time-critical interbank and corporate transactions (above threshold) instantaneously one-by-one.
4. **Bangla QR:** Unified national EMVCo QR code standard allowing customers to pay at any shop using any connected bank or MFS app.

**Significance:** Together, they reduce cash dependency, make payments faster and safer, and connect the entire banking and MFS ecosystem nationwide.

---

### Q14. What is a Cross-Border Payment System? Explain its challenges.
**Definition:**  
A **Cross-Border Payment System** processes financial transactions where the sender and receiver (or their banks) are located in **different countries** (e.g., international trade, remittances, card purchases abroad).

**Major Challenges:**
1. **High Transaction Costs:** Multiple correspondent banks charge fees at every hop.
2. **Settlement Delays:** Time zone differences, bank holidays, and manual checks delay transfers for 1–5 days.
3. **Foreign Exchange (FX) Conversion:** Fluctuating exchange rates and hidden currency conversion markups.
4. **Regulatory Compliance:** Different AML, KYC, sanctions, and central bank FX laws in every country.
5. **Security & Fraud:** Higher risk of cyberattacks and cross-border disputes across multiple networks.

---

### Q15. Propose an architecture for a commercial bank's secure, interoperable digital payment platform.
1. **Payment Gateway and Payment Switch:** Deploy a redundant **Payment Gateway** for web/app merchants and an internal **Payment Switch** supporting ISO 8583 / ISO 20022 messaging.
2. **Bank and MFS Integration:** Connect via secure REST APIs to **NPSB, BEFTN, RTGS, Bangla QR**, card networks (Visa/Mastercard/TakaPay), and MFS providers (bKash, Nagad, Rocket).
3. **Real-Time Transaction Processing:** Use clustered application servers and load balancers with low-latency message queues so retail transfers complete in under 2 seconds.
4. **Authentication and Authorization:** Implement OAuth 2.0/mTLS for APIs, **3-D Secure**, MFA/OTP, biometric app login, and RBAC for internal staff.
5. **Encryption and Transaction Security:** Enforce TLS 1.3 in transit, AES-256 at rest, **Tokenization** for card storage, HSMs for PIN/key protection, WAF, and **PCI DSS** compliance.
6. **Fraud Detection and Monitoring:** Integrate real-time AI/ML anomaly scoring and rule engines (velocity limits, geo-checks) with 24/7 SIEM alerts.
7. **Transaction Reconciliation and Settlement:** Automate end-of-day matching between internal CBS ledgers, switch logs, and Bangladesh Bank settlement accounts to catch any mismatch quickly.
8. **Disaster Recovery and Regulatory Compliance:** Maintain an Active-Active DR site (low RTO/RPO), immutable audit trails, automated AML/BFIU reporting, and full adherence to Bangladesh Bank guidelines.
