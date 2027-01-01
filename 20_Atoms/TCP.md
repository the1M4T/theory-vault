---
type: model
status: in progress
domain:
  - "[[MOC - Computer Networks]]"
created: 2026-12-30
---


> [!abstract] Feynman Intuition (ELIF)
> **TCP** (Transmission Control Protocol) is one of the core **transport-layer protocols** in the TCP/IP (and OSI) model created by Vint Cerf and Bob Kahn in 1974. It's a **reliable, ordered, and error-free** data delivery between applications running on different devices across a network.
> 
> Used where **data completness matters more than minimal latency**: web browsing (HTTP/HTTPS), file transfer (FTP), email (SMTP, IMAP), remote terminals (SSH)

**Resources**
<!-- - [Title](https://...) -->

---

## 1. Formal Statement

> [!info] Key Features of TCP
> - **Connection-oriented**: before data transfer begins, the sender and receiver must formally establish a connection
> - **Reliability**: every received chunk of data (segment) is acknowledged by the receiver (**ACK**). If a packet is long along the way, TCP automatically retransmits it
> - **Ordered delivery**: because packets on an IP network can take different routes and arrive out of order, TCP numbers every byte (**Sequence Number**) and reassembles the message properly on the receiving end
> - **Flow Control**: the sender doesn't overwhelm the receiver with data faster than it can process (managed via the **sliding window mechanism**)
> - **Congestion Control**: the protocol detects network bottlenecks and slows down transmission to prevent the network from collapsing

> [!info] How TCP Establishes a Connection (Three-way Handshake)
> 1. **SYN (Synchronize)**: the client sends a packet requesting a connection and provides its initial sequence number
> 2. **SYN-ACK (Synchronize-Acknowledge)**: the server responds, acknowledging the request and sending its own sequence number
> 3. **ACK (Acknowledge)**: the client acknowledges the server's response, from this point the connection is active (ESTABLISHED) and data can flow

---

## 2. Graph Dependencies
* **Prerequisites:**
* **Consequences:**
* **Generalizes / Special case of:**

---

## 3. Traps & Edge Cases

> [!warning] Watch the assumptions!
> - Acknowledgments and retransmissions introduce extra latency and header data (a TCP header >20 bytes)

---

## 4. Active Recall
#flashcards/networks
<!-- Add cards using: Question :: Answer -->
