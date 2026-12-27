---
type: model
status: draft
domain:
  - "[[MOC - Signals & Systems]]"
created: 2026-12-26
---


> [!abstract] Feynman Intuition (ELIF)
> Analog filters are **electronic circuits** designed to process continuous-time, continuous-amplitude signals by passing specific frequency bands and attenuating others. They rely on physical properties of electronic components. 

**Resources**
- [All About Electronics — Analog Filters Playlist](https://youtube.com/playlist?list=PLwjK_iyK4LLCQkfK92vdh3gAXoaOXXQDu&si=lbhmWgj9JfU7i2O2)

---

## 1. Types of Filters

> [!info] By Frequency Response (What they do)
> - **LPF**: Low-Pass (passes frequencies below cutoff)
> - **HPF**: High-Pass (passes frequencies over cutoff)
> - **BPF**: Band-Pass (passes a range of frequencies)
> - **Notch**: Band-Stop (blocks a range of frequencies)
> - **APF**: All-Pass (passes all frequencies equally)

> [!info] By Approximation / Topology (How they transition)
> - **Butterworth**: Maximally flat magnitude response in the passband and a monotonic roll-off. Prioritizes amplitude accuracy over the sharpest possible transition.
> - **Chebyshev (Type I)**: Achieves a steeper roll-off than a Butterworth by allowing rquiriplle in the passband. The pase response is noticeably nonlinear near the cutoff. 
> - **Inverse Chebyshev (Type II)**: Flat in the passband, with ripple pushed into the stopband. 
> - **Elliptic (Cauer)**
> - **Bessel (Thomson)**

**Core Mechanism:** Real analog filters aren't ideal and their cutoff isn't razor sharp. 

---

## 2. Graph Dependencies
* **Prerequisites:** [[Frequency Response]], [[Transfer Function]]
* **Consequences:**
* **Generalizes / Special case of:**

---

## 3. Traps & Edge Cases

> [!warning] Watch the assumptions!
> What breaks when a key assumption is dropped? Give the simplest counterexample.

---

## 4. Active Recall
#flashcards/signals
<!-- Add cards using: Question :: Answer -->
