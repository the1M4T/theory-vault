---
type: model
status: in progress
domain:
  - "[[MOC - Optical Communications]]"
created: 2027-01-01
---


> [!abstract] Feynman Intuition (ELIF)
> **SDH** (Synchronous Digital Hierarchy, ITU-T G.707) and **SONET** (Synchronous Optical Network, ANSI) are synchronous **optical transport multiplexing standards** used to carry high-capacity digital traffic (legacy PDH streams such as E1/T1, ATM, and IP/Ethernet over GFP/POS) across fiber-optic core and metro networks. 
> 
> Conceptually they are the same architecture – one network-wide clock, ${}125 \micro s{}$ frames, pointers, and sub-${}50 ms{}$ ring protection – adapted for Europe/global ITU-T markets (SDH) and North America (SONET)
> 
> SONET was created by Rodney Boehm in Bellcore and approved by ANSI in 1988. In parallel, CCITT (today ITU-T) adapted the system to European standards under the name SDH the same year.

**Resources**
<!-- - [Title](https://...) -->

---

## 1. Formal Statement

> [!info]  Core Frame & Rate Mechanics 
> - **Fixed frame period: $125\ \mu\text{s}$** (8,000 frames/s) across all hierarchy levels – locked to the 8 kHz PCM voice sampling clock
> - **Base SDH STM-1 frame**: ${}9{}$ rows ${}\times 270{}$ columns ${}=2,430$ bytes, giving: 
> $$
> 2430 \times 8 \times 8000 = 155.52\ \text{Mbps}
> $$
> - **Scaling rule:** row count (9) and frame duration ($125\ \mu\text{s}$) stay constant; column count scales with the multiplexing factor ($9 \times 270N$ bytes in SDH STM-N, or $9 \times 90N$ bytes in SONET STS-N)

**Core Mechanism:** What is the key idea that makes this work?

---

## 2. Graph Dependencies
* **Prerequisites:** [[Multiplexing]]
* **Consequences:**
* **Generalizes / Special case of:**

---

## 3. Traps & Edge Cases

> [!warning] Watch the assumptions!
> - Legacy **PDH** (Plesiochronous Digital Hierarchy) suffered from slight clock tolerances between nodes. Multiplexing and demultiplexing required **bit stuffing (justification)** and full **demultiplexing down to lower rates** just to drop or insert a single E1 (2.048 Mb/s) or T1 (1.544 Mb/s) tributary. SDH/SONET solves this with a single master clock and **pointers** that absorb phase/frequency offsets without tearing down the frame
> - In modern backbones, both SDH and SONET are largely retired or replaced by **OTN** (ITU-T G.709) and **packet-optical / MPLS-TP / coherent DWDM** architectures, though legacy utility, rail, defense, and enterprise leased lines still encounter them (often bridged over IP/MPLS via circuit emulation)

---

## 4. Active Recall
#flashcards/optics
<!-- Add cards using: Question :: Answer -->
