---
type: method
status: complete
domain:
  - "[[MOC - Computer Networks]]"
created: 2027-01-02
---


> [!abstract] "Which output port does this data go to?"
> **Switching techniques** define how a network allocates resources and forwards data from source to destination across intermediate nodes. They represent a fundamental trade-off between **deterministic QoS / low delay** (circuit switching) and **efficient bandwidth utilization for bursty traffic** (packet switching), with **cell switching (ATM)** acting as a fixed-size hybrid designed for hardware-speed switching and strict QoS
> 
> - Dedicated path, wasted bandwidth during silence, **CBR** -> **Circuit switching**
> - Variable-length packets, independent routing, no QoS guarantees by default -> **Datagram packet switching (IP)**
> - Variable-length packets, pre-established label-switched path -> **Virtual-circuit packet switching (MPLS / Frame Relay)**
> - Fixed 53 B cells (5 B header + 48 B payload), hardware switching, connection-oriented QoS -> **Cell switching (ATM)**
> - Whole meesages and store-and-forward -> **Message switching**

**Resources**
- [Neso Academy – Switching Techniques in Computer Networks](https://www.youtube.com/watch?v=-HlJ4psu5aU)

---

## 1. Formal Statement

> [!info] Circuit Switching
> - Continuous bit stream / fixed time slot
> - Dedicated physical/logical path reserved for the full session duration
> - Connection-oriented
> - Latency & jitter are very low, constant and predictable
> - Examples: PSTN, ISDN, classical TDM (E1/T1), SDH/SONET

> [!info] Message Switching
> - Entire unsegmented message (variable length)
> - Store-and-forward hop-by-hop using full destination address; buffered at each node without prior path setup 
> - Connectionless
> - Latency & jitter high and unbounded 
> - Examples: Legacy telegraphy, early store-and-forward mail/telex networks

> [!info] Packet Switching (Datagram)
> - Variable-length packets (e.g. up to ${}1500 \text{B}{}$ in Ethernet)
> - Each packet routed independently per full destination address; no path reservation
> - Connectionless
> - Latency & jitter vary
> - Examples: IP, Ethernet

> [!info] Packet Switching (Virtual Circuit)
> - Variable-length packets
> - Logical path (VC) established before transfer; packets follow the same route using short labels
> - Connection-oriented
> - Latency & jitter vary, more predictable than datagram
> - Examples: Frame Relay, X.25, **MPLS**

> [!info] Cell Switching (ATM - Asynchronous Transfer Mode)
> - Fixed, small cells (exactly **53 B**):
>   > - **5 B header**: carries Virtual Path Identifier / Virtual Channel Identifier (VPI/VCI), payload type, cell loss priority, and header error control (HEC)
>   > - **48 B payload**: user data (historically a compromise between the US proposal of 64 B and the European proposal of 32 B to limit packetization delay for voice)
> - **Two core benefits of a small, fixed cell size**:
>   > 1. **Lower and predictable delay/jitter**: a short 53 B cell does not monopolize a link the way a 1500 B packet can, enabling tight **QoS** control for real-time voice and video
>   > 2. **Hardware-speed switching**: fixed length and fixed header offsets let ASIC-based switches parse and forward cells directly in hardware rather than slower software lookups
>- Virtual paths/channels (VPI/VCI) set up prior to transfer
> - Connection-oriented


---

## 2. Graph Dependencies
* **Prerequisites:** [[Multiplexing]]
* **Consequences:**
* **Generalizes / Special case of:**

---

## 3. Traps & Edge Cases

> [!warning] Watch the assumptions!
> Key trade-off of **ATM** ("cell tax"): a 5 B header on a 53 B cell yields a fixed overhead of ${}\frac{5}{53} \approx 9.4{}$ % – substantially higher than large Ethernet/IP frames – which contributed to ATM being largely superseded by Ethernet and IP/MPLS in modern core networks

---

## 4. Active Recall
#flashcards/networks
<!-- Add cards using: Question :: Answer -->
