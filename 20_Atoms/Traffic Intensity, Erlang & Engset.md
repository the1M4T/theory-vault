---
type: model
status: draft
domain:
  - "[[MOC - Computer Networks]]"
created: 2027-01-01
---


> [!abstract] Feynman Intuition (ELIF)
> **Teletraffic theory models** how arrivals, holding times, and finite server/trunk pools interact so engineers can dimension capacity without over-provisioning.
> They basically tell us how many channels the network needs so calls don't get blocked too often under a given load.
> - **Traffic Intensity** – measures the load
> - **Erlang B** – blocking while infinite users (${}P_{b}{}$ probability of a block)
> - **Erlang C** – queuing while infinite users (${}P_{c}{}$ probability of a queue and mean wait time)
> - **Engset** – blocking while finite users (${}P_{b}{}$ probability of a block, a busy user does not generate new traffic)

**Resources**
<!-- - [Title](https://...) -->

---

## 1. Formal Statement

> [!info] Theorem / Definition
> - **Traffic intensity (${}A{}$)**: the average number of simultaneously occupied channels/servers over an observation interval. Standard units are **Erlangs** (1 Erl = 1 channel occupied continuously for 100% of the period) and **CCS** (Centum Call Seconds, where 36 CCS = 1 Erl for a one-hour period)
> - **Erlang B (loss system, ${}B{}$)**: models a **blocked-calls-cleared** system with **infinite sources** and Poisson arrivals (no queue; blocked calls are lost). Used to compute blocking probability ${}E_{B}(A,N){}$ for ${}N{}$ trunks
> - **Erlang C (delay/queuing system, ${}C{}$**: models a **blocked-calls-delayed** system with **infinite sources** and an unbounded queue (no calls are dropped; waiting time follows a queue distribution). Used in call centers and queuing-backed resource pools
> - **Engset formula**: models a loss system with a **finite population of ${}S{}$ sources** (${}S{}$ finite rather than ${}\infty{}$). Because active sources cannot generate new calls while already in service, arrival rates decrease under heavy load – making Engset more accurate than Erlang B for small, dedicated subscriber groups (e.g. a smal PBX or niche radio net)

**Core Mechanism:** What is the key idea that makes this work?

---

## 2. Graph Dependencies
* **Prerequisites:** [[GoS, QoS & QoE]]
* **Consequences:**
* **Generalizes / Special case of:**

---

## 3. Traps & Edge Cases

> [!warning] Watch the assumptions!
> What breaks when a key assumption is dropped? Give the simplest counterexample.

---

## 4. Active Recall
#flashcards/networks
<!-- Add cards using: Question :: Answer -->
