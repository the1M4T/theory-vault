---
type: model
status: complete
domain:
  - "[[MOC - Computer Networks]]"
created: 2027-01-01
---


> [!abstract] Feynman Intuition (ELIF)
> **Integrated Services Digital Network** is a set of **ITU-T** telecommunications standards introduced in 1980 at **Bell Labs** that enables **voice, data, and signaling to be carried end-to-end digitally** over existing copper infrastructure (subscriber twisted pair) as well as inter-exchange trunks

**Resources**
<!-- - [Title](https://...) -->

---

## 1. Formal Statement

> [!info] Key Characteristics
> - **Faster call setup and caller features**: no "blind dialing" like analog lines; digital signaling enables CLIP, supplementary services, and multiple concurrent sessions
> - **Plane separation (user vs. control)**: 
> > - **B channels**: user payload traver – ${}64{}$ kb/s
> > - **D channel**: control and signaling (e.g. DSS1 on the access side, SS7/ISUP in the core) – ${}16{}$ kb/s in **BRA** and ${}64{}$ kb/s in **PRA**
> - **Two primary access rates:**
> > - **BRA** – Basic Rate Access: ${}2B+D{}$ (${}144{}$ kb/s user payload, ${}192{}$ kb/s at the S/T interface)
> > - **PRA** – Primary Rate Access: **E1** in Europe (${}30B+D{}$, ${}2048{}$ kb/s, HDB-3 line coding), **T1** in North America/Japan (${}23B+D{}$, ${}1544{}$ kb/s)

---

## 2. Graph Dependencies
* **Prerequisites:** [[Multiplexing]]
* **Consequences:**
* **Generalizes / Special case of:**

---

## 3. Traps & Edge Cases

> [!warning] Watch the assumptions!
> - Legacy **PSTN** was designed for analog speech: call setup used tones/pulses inside the same band as voice, and data required modems. **ISDN** unified the transport layer – at the bit level, "everything is a stream" (voice is simply sampled to **64 kb/s** per PCM G.711)
> - In greenfield deployments, ISDN has largely been superseded by **VoIP / SIP / IMS** and broadband access (**FTTH, xDSL, LTE/5G**), but in **legacy telecom** (**PBX** systems, alarm/telemetry lines, certain carrier interconnects) it still shows up – often bridged to IP via **MGW / SBC** gateways

---

## 4. Active Recall
#flashcards/networks
<!-- Add cards using: Question :: Answer -->
