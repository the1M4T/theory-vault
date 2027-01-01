---
type: model
status: in progress
domain:
  - "[[MOC - Optical Communications]]"
created: 2027-01-01
---


> [!abstract] Feynman Intuition (ELIF)
> 1–3 sentences without jargon. What does this concept actually do? What is the simplest physical, geometric, or computational analogy?

**Resources**
<!-- - [Title](https://...) -->

---

## 1. Formal Statement

| Band (Name) | Range $[\text{nm}]$ | Window / Physical Feature | Typical Attenuation | Key Applications & Exam Context |
| :--- | :--- | :--- | :--- | :--- |
| **O** (*Original*) | **$1260\text{–}1360$** | **Window II** ($\sim 1310\ \text{nm}$), zero chromatic dispersion in G.652 | $\sim 0.35\ \text{dB/km}$ | LAN/MAN networks, short- and medium-reach links, **PON** (upstream $1310\ \text{nm}$). |
| **E** (*Extended*) | **$1360\text{–}1460$** | Contains **water peak** ($\mathrm{OH}^{-}$) around **$1383\ \text{nm}$** | Variable (high in older fibers; lower in G.652.D) | Extension for **CWDM** ($20\ \text{nm}$ channel spacing), only in *low-water-peak* fibers (e.g., **G.652.D**). |
| **S** (*Short*) | **$1460\text{–}1530$** | Region of decreasing attenuation before Window III | $\sim 0.25\ \text{dB/km}$ | **CWDM** systems, **FTTH/GPON** access networks (downstream $1490\ \text{nm}$). |
| **C** (*Conventional*) | **$1530\text{–}1565$** | **Window III** ($\sim 1550\ \text{nm}$), global minimum attenuation of silica | **$\sim 0.20\ \text{dB/km}$** | Backbone of long-haul links, **DWDM**, and primary operating band of **EDFA** amplifiers. |
| **L** (*Long*) | **$1565\text{–}1625$** | Extension of Window III | $\sim 0.20\text{–}0.25\ \text{dB/km}$ | Capacity expansion for **DWDM** systems (L-band EDFA or Raman amplifiers). |

**Core Mechanism:** What is the key idea that makes this work?

---

## 2. Graph Dependencies
* **Prerequisites:**
* **Consequences:**
* **Generalizes / Special case of:**

---

## 3. Traps & Edge Cases

> [!warning] Watch the assumptions!
> What breaks when a key assumption is dropped? Give the simplest counterexample.

---

## 4. Active Recall
#flashcards/optics
<!-- Add cards using: Question :: Answer -->
