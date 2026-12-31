# Chapter 10: Data Communication

> **Exam Style:** Simple, clear, and easy-to-remember points for Bangladesh Bank AD (ICT) Written Exam.

---

## A. Fundamental Concepts

### Q1. What is Data Communication? Explain its 5 components and characteristics.
**Definition:**  
**Data Communication** is the exchange of digital data between two or more devices through a transmission medium (such as a cable or wireless signal).

**Five Fundamental Components:**
1. **Sender:** The device that creates and sends the data (e.g., computer, smartphone).
2. **Receiver:** The device that receives the data (e.g., server, printer, phone).
3. **Message:** The actual information being sent (text, numbers, image, audio, video).
4. **Transmission Medium:** The physical path or wireless channel carrying the message (fiber cable, Wi-Fi, radio waves).
5. **Protocol:** The agreed set of rules that both sender and receiver follow to understand each other (e.g., TCP/IP, HTTP).

**Characteristics of Effective Data Communication:**
- **Delivery:** Data must reach the correct destination device/user.
- **Accuracy:** Data must arrive accurately without corruption or missing bits.
- **Timeliness:** Data must arrive on time (especially vital for video calls and banking).
- **Jitter:** Variation in packet arrival time should be as low as possible for smooth audio/video.

---

### Q2. Explain Simplex, Half-Duplex, and Full-Duplex communication modes.

| Mode | How Data Flows | Example |
|---|---|---|
| **Simplex** | **One-way only** (Sender always sends, Receiver only receives) | Keyboard to CPU, TV/Radio broadcast |
| **Half-Duplex** | **Both ways, but one at a time** (Wait for turn) | Walkie-talkie |
| **Full-Duplex** | **Both ways at the same time** (Simultaneous) | Telephone call, modern Ethernet, mobile chat |

---

### Q3. Differentiate between Analog and Digital Signals. Why is digital communication better?
- **Analog Signal:** A continuous wave that changes smoothly over time (like human voice or old FM radio).
- **Digital Signal:** A discrete signal made of distinct voltage levels representing binary `0`s and `1`s.

```text
Analog:   /‾‾\    /‾‾\      (Smooth continuous wave)
              \__/    \__/

Digital:   ┌──┐  ┌──┐       (Discrete steps: 1 and 0)
         ──┘  └──┘  └──
```

**Advantages of Digital Communication over Analog:**
1. **Less Noise & Errors:** Easy to clean and regenerate exact `0`s and `1`s over long distances.
2. **Easy Encryption:** Digital data is easily encrypted for banking and security.
3. **Compression & Storage:** Digital files can be compressed to save bandwidth and stored on disks/clouds.
4. **Multiplexing:** Voice, video, and text can all travel together as digital packets on the same line.

---

### Q4. Differentiate between Serial vs Parallel and Synchronous vs Asynchronous Transmission.

**Serial vs Parallel Transmission:**
- **Serial Transmission:** Sends bits **one after another** over a single wire. *(Examples: USB, SATA, Ethernet, Fiber — best for long distances, no wire interference.)*
- **Parallel Transmission:** Sends **multiple bits (e.g., 8 bits) at the same time** over multiple wires. *(Examples: Internal CPU-to-RAM data bus — fast for short distances, costly and skewed over long cables.)*

**Synchronous vs Asynchronous Transmission:**
- **Asynchronous Transmission:** Sends data **1 byte (character) at a time**, wrapped with a **Start bit** and **Stop bit**, with random gaps between bytes. *(Example: Keyboard typing, older serial ports.)*
- **Synchronous Transmission:** Sends a continuous **large block/frame of data** controlled by a shared clock signal—no start/stop bits per byte, making it much faster. *(Example: High-speed Ethernet, network file transfers.)*

---

## B. Transmission Media and Techniques

### Q5. Classify Transmission Media into Guided and Unguided Media.
**Guided Media (Wired — signals travel inside physical cables):**
1. **Twisted Pair Cable (UTP/STP):** Two insulated copper wires twisted together to reduce interference. Cheap and used in office LANs (Cat5e, Cat6).
2. **Coaxial Cable:** Central copper wire surrounded by insulation and braided metal shield. Better shielding; used in cable TV/broadband.
3. **Optical Fiber:** Thin glass/plastic strands carrying **light pulses**. Ultra-fast, immune to electromagnetic noise, covers huge distances; used in internet backbones and bank WANs.

**Unguided Media (Wireless — signals travel through air):**
1. **Radio Waves:** Travel in all directions and pass through walls; used in Wi-Fi, Bluetooth, FM radio, mobile networks.
2. **Microwaves:** High-frequency, line-of-sight beams between towers or satellites; used for long-distance telecom and satellite links.
3. **Infrared:** Short-range line-of-sight waves that cannot pass through walls; used in TV remotes.

---

### Q6. What is Multiplexing? Explain FDM, TDM, and WDM with diagrams.
**Multiplexing** is a technique that combines **multiple signals** from different senders so they can share **one single communication channel** simultaneously, saving cost and cables.

```text
Sender 1 ──┐                       ┌──► Receiver 1
Sender 2 ──┼──► [ MUX ] ═══► [ DEMUX ] ──► Receiver 2
Sender 3 ──┘    (One Shared Line)  └──► Receiver 3
```

1. **FDM (Frequency Division Multiplexing):** Splits the channel's **frequency bandwidth** into separate bands (like different FM radio stations playing at the same time). Used for analog signals.
2. **TDM (Time Division Multiplexing):** Gives each user a tiny **time slot** in rotation on the same frequency. Used for digital signals.
3. **WDM (Wavelength Division Multiplexing):** Sends **different colors (wavelengths) of laser light** simultaneously down one single optical fiber cable—multiplying fiber capacity massively.

---

### Q7. What is Modulation? Explain AM, FM, PM, and Analog vs Digital Modulation.
**Modulation** is the process of mixing a low-frequency message signal onto a high-frequency **carrier wave** so it can travel long distances cleanly.

- **AM (Amplitude Modulation):** Varies the **height (amplitude)** of the carrier wave according to the message. (Simple, but easily affected by noise.)
- **FM (Frequency Modulation):** Varies the **frequency** of the carrier wave. (Much clearer sound, resists noise well.)
- **PM (Phase Modulation):** Varies the **phase (starting angle)** of the carrier wave.

**Analog vs Digital Modulation:**
- *Analog Modulation (AM, FM, PM):* Carries continuous analog signals (voice/music) on an analog carrier.
- *Digital Modulation (ASK, FSK, PSK, QAM):* Carries binary digital data (`0` and `1`) by shifting amplitude, frequency, or phase (used in Wi-Fi, 4G/5G, modems).

---

### Q8. Explain Bandwidth, Bit Rate, Baud Rate, Throughput, Latency, and Jitter.
- **Bandwidth:** Maximum capacity or frequency range of a channel (analog: Hz; digital: max theoretical bps).
- **Bit Rate:** Number of **bits sent per second** (bps).
- **Baud Rate:** Number of **signal changes (symbols) per second**.
- **Throughput:** The **actual** amount of data successfully delivered per second (usually lower than bandwidth due to traffic/errors).
- **Latency:** Time delay for a data packet to travel from sender to receiver (measured in milliseconds).
- **Jitter:** Inconsistency or variation in latency between packets (causes choppy voice/video).

**Bit Rate vs Baud Rate:**  
`Bit Rate = Baud Rate × Number of bits per signal unit`. If each signal change carries 4 bits (e.g., 16-QAM) and Baud Rate is 1,000 baud, then Bit Rate = 4,000 bps.

---

## C. Error Detection and Network Protocols

### Q9. Explain Error Detection and Correction methods.
During transmission, electrical noise can flip `0` to `1`. Methods to catch/fix this:
1. **Parity Check:** Adds 1 extra parity bit to make the total number of `1`s even (even parity) or odd (odd parity). Detects 1-bit errors only.
2. **Checksum:** Adds all data blocks together, takes the 1's complement, and sends it along. The receiver adds them again to verify zero errors (used in TCP/UDP/IP).
3. **CRC (Cyclic Redundancy Check):** Divides the data by a binary polynomial and appends the remainder (*CRC bits*). Very strong at catching burst errors; used in Ethernet and Wi-Fi.
4. **Hamming Code:** Places extra parity bits at powers of 2 (1, 2, 4, 8...) inside the data—capable of both **detecting 2-bit errors and automatically correcting 1-bit errors** without resending.

---

### Q10. What is Flow Control? Explain Stop-and-Wait, Sliding Window, Go-Back-N, and Selective Repeat.
**Flow Control** prevents a fast sender from overwhelming a slow receiver with too much data at once.

1. **Stop-and-Wait:** Sender sends **1 frame**, then waits for an Acknowledgment (ACK) before sending the next. *(Simple, but wastes time on long links.)*
2. **Sliding Window:** Sender can send **multiple frames (`W` frames)** continuously without waiting for each ACK, making full use of bandwidth.

**Go-Back-N ARQ vs Selective Repeat ARQ:**
- **Go-Back-N ARQ:** If frame #3 is lost, the sender resends frame #3 **and all frames after it** (#3, #4, #5...), even if #4 and #5 arrived safely.
- **Selective Repeat ARQ:** The receiver keeps valid out-of-order frames (#4, #5) in a buffer, so the sender resends **only the missing frame #3** (faster and saves bandwidth, though receiver logic is slightly more complex).

---

### Q11. Explain common communication protocols, applications, and default port numbers.

| Protocol | Full Form | Application / Function | Default Port(s) |
|---|---|---|---|
| **HTTP** | Hypertext Transfer Protocol | Transfers unencrypted web pages | 80 |
| **HTTPS** | HTTP Secure | Encrypted web browsing using SSL/TLS | 443 |
| **FTP** | File Transfer Protocol | Uploads/downloads files between client and server | 20 (data), 21 (control) |
| **SMTP** | Simple Mail Transfer Protocol | **Sends** emails from client to server and between mail servers | 25 / 587 |
| **POP3** | Post Office Protocol v3 | **Downloads** emails to one device (often deletes from server) | 110 |
| **IMAP** | Internet Message Access Protocol | **Syncs** emails across multiple devices while keeping them on server | 143 |
| **TCP** | Transmission Control Protocol | Reliable, ordered, connection-oriented transport | Transport Layer (N/A) |
| **UDP** | User Datagram Protocol | Fast, connectionless transport for streaming/DNS | Transport Layer (N/A) |

---

## D. Practical and Analytical Questions

### Q12. What is Network Topology? Explain Bus, Star, Ring, Mesh, Tree, and Hybrid topologies.
**Network Topology** is the physical or logical layout showing how devices and cables are arranged in a network.

```text
Bus:  ──●──●──●──     Star:   ●     Ring: ●───●    Mesh: ●───●
                             ╱│╲          │   │          │╲ ╱│
                            ● ● ●         ●───●          ●───●
```

1. **Bus:** All devices share one single main cable (*backbone*). *Pros:* Cheap, easy. *Cons:* Main cable break stops entire network.
2. **Star:** Every device connects to a central **Switch/Hub**. *Pros:* Easy to fix; one cable break affects only 1 PC. *Cons:* Fails if central switch dies. (Most common in offices/banks.)
3. **Ring:** Devices connect in a closed circle; data passes node to node. *Pros:* Equal access, no collisions. *Cons:* One break disrupts the ring (unless dual-ring).
4. **Mesh:** Every device connects directly to every other device (`n(n-1)/2` links). *Pros:* Highest reliability/redundancy. *Cons:* Very expensive cabling.
5. **Tree:** Star networks connected to a central backbone in a hierarchy. *Pros:* Easy to expand across floors. *Cons:* Backbone failure splits network.
6. **Hybrid:** Combines two or more topologies (e.g., Star-Mesh in large bank networks) for balance of cost and reliability.

---

### Q13. Explain Switching and differentiate Circuit, Packet, and Message Switching.
**Switching** is how data moves across shared intermediate network nodes from sender to receiver.

| Feature | Circuit Switching | Packet Switching | Message Switching |
|---|---|---|---|
| **How It Works** | Reserves a **dedicated physical path** before sending data | Splits data into small **packets** routed independently | Sends the **whole message** hop-by-hop (Store & Forward) |
| **Bandwidth Use** | Fixed; wasted when idle | Dynamic; shared efficiently | Shared, but needs large node storage |
| **Delay** | Setup delay first, then constant zero delay | Very fast (milliseconds), slight variable delay | High delay |
| **Example** | Traditional telephone (landline) calls | **The Internet**, Web, Email, VoIP | Early telegraph / store-and-forward relays |

---

### Q14. Numerical: Bandwidth = 4 kHz, SNR = 30 dB. Explain Shannon's Capacity Theorem and calculate maximum channel capacity.
**Shannon's Capacity Theorem:**  
It defines the theoretical maximum data rate (in bits per second) that can be sent error-free over a noisy communication channel of given bandwidth and Signal-to-Noise Ratio (SNR):

$$C = B \times \log_2(1 + \text{SNR})$$

**Given:**
- Bandwidth, $B = 4\text{ kHz} = 4000\text{ Hz}$
- $\text{SNR}_{\text{dB}} = 30\text{ dB}$

**Step 1: Convert SNR from dB to a linear ratio**
$$\text{SNR}_{\text{dB}} = 10 \log_{10}(\text{SNR})$$
$$30 = 10 \log_{10}(\text{SNR}) \implies \log_{10}(\text{SNR}) = 3 \implies \text{SNR} = 10^3 = 1000$$

**Step 2: Calculate Channel Capacity ($C$)**
$$C = 4000 \times \log_2(1 + 1000) = 4000 \times \log_2(1001)$$
Since $\log_2(1001) \approx 9.9672$ (note: $\log_2(1024) = 10$):
$$C \approx 4000 \times 9.9672 \approx 39,869\text{ bps} \approx 39.87\text{ kbps}$$

**Answer:** The maximum theoretical channel capacity is approximately **39.87 kbps** (or **39,869 bps**).

---

### Q15. Design a secure data communication infrastructure between a bank's Head Office and branches.
1. **Transmission Media Selection:** Use **Optical Fiber** (high speed, noise-free) for primary links between Head Office and branches, with 4G/5G wireless or secondary ISP links as backup; use Cat6 Twisted Pair inside branch LANs.
2. **Network Topology:** Use a **Star Topology** inside each branch (PCs connected to redundant switches) and a **Hybrid Star-Mesh Topology** across the WAN connecting branches to Head Office and DR site.
3. **Bandwidth Requirements:** Calculate peak load (CBS terminals, ATMs, CCTV, VoIP) and allocate dedicated guaranteed bandwidth (e.g., 50–100 Mbps+ per branch, 1–10 Gbps at Head Office) with QoS prioritizing payment traffic.
4. **TCP/IP Communication Protocols:** Use **TCP** for reliable core banking/database traffic, **HTTPS/TLS** for web portals, **OSPF/BGP** for dynamic routing, and **SNMP** for management.
5. **Error Detection and Correction:** Rely on Ethernet/Fiber **CRC** at the Data Link layer and **TCP Checksums/Retransmission** at the Transport layer to ensure zero corrupted banking data.
6. **Encryption and Secure Transmission:** Establish **IPsec Site-to-Site VPN** tunnels across WAN links and enforce **TLS 1.3** end-to-end so intercepted packets cannot be read.
7. **Redundancy and Fault Tolerance:** Deploy dual ISPs, dual routers, and automatic failover routing (`N+1`) so a cut fiber cable never takes a branch offline.
8. **Network Performance Monitoring:** Use centralized NMS/SIEM tools to watch bandwidth utilization, latency, jitter, packet loss, and link uptime 24/7.
