---
type: model
status: in progress
domain:
  - "[[MOC - Computer Networks]]"
created: 2026-12-30
---


> [!abstract] Feynman Intuition (ELIF)
> **UDP** (User Datagram Protocol) is the other core transport-layer protocol in the TCP/IP (and OSI) model created by David P. Reed at MIT in 1977. It's primary job is to deliver data **as quickly and with as little overhead as possible**, without bothering to verify whether it arrived intact or in order.
> 
> Used where **low latency and speed matter more than guaranteed delivery**: real-time video and voice calls (VoIP), online multiplayer gaming, live streaming, DNS lookups, DHCP, and NTP (time synchronization)

**Resources**
<!-- - [Title](https://...) -->

---

## 1. Formal Statement

> [!info] Key Features of UDP
> - **Connectionless**: there is no handshake before sending data, the sender simply attaches the destination IP and port and starts transmitting datagrams immediately
> - **Best-effort delivery (Unreliable)**: UDP does not use acknowledgments (ACK), and it does not retransmit lost packets. If a datagram diappears along the way, it's gine unless the application itself handles it
> - **No guaranteed ordering**: packets can take different routes across the IP network and arrive out of order. UDP does not number bytes or reassemble them
> - **No flow or congestion control**: the sender transmits as fast as the application produces data, regardless of whether the receiver or network is congested
> - **Minimal overhead**: a UDP header is only **8 bytes**, containing just four fields: Source Port, Destination Port, Length, and Checksum

> [!info] How UDP Works (No Handshake)
>1. **Sender packages data**: the application hands a chunk of data to the transport layer, which wraps it into a UDP datagram with an 8-byte header
>2. **Immediate transmission**: the datagram is passed directly to the IP layer and sent out onto the network – no SYN, SYN-ACK, or ACK required
>3. **Optional checksum verification**: upon arrival, the receiver can check the basic checksum for bit errors (If corrupted, the datagram is simply discarded) and pass the data up to the listening port


---

## 2. Graph Dependencies
* **Prerequisites:**
* **Consequences:**
* **Generalizes / Special case of:**

---

## 3. Traps & Edge Cases

> [!warning] Watch the assumptions!
> - Modern protocols like **QUIC** / **HTTP/3** run on top of UDP, implementing their own custom reliability, encryption, and congestion control in user space to avoid TCP's head-of-line blocking and handshake latency

---

## 4. Active Recall
#flashcards/networks
<!-- Add cards using: Question :: Answer -->
