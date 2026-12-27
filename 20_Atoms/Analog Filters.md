---
type: model
status: in progress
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
> - **Butterworth**: Maximally flat magnitude response in the passband and a monotonic roll-off (${}-20n \quad dB /decade{}$). Prioritizes amplitude accuracy over the sharpest possible transition.
> 
> - **Chebyshev (Type I)**: Achieves a steeper roll-off than a Butterworth by allowing rquiriplle in the passband. The pase response is noticeably nonlinear near the cutoff. 
> 
> - **Inverse Chebyshev (Type II)**: Flat in the passband, with ripple pushed into the stopband. Sharper transition than Butterworth while preserving passband flatness, more complex circuit.
> 
> - **Elliptic (Cauer)**: Allows ripple in both. Steepest possible transition, worst phase distortion and group delay variation.
> 
> - **Bessel (Thomson)**: Maximally flat group delay (linear phase response) in the passband. Slowest magnitude roll-off, preserves the time-domain shape of pulses and square waves with minimal overshoot or ringing.

> [!info] By Implementation
> - **Passive Filters**: Built solely from RLC components. Require no external power, handle high frequencies well, introduce no active noise. Cannot provide gain, suffer from loading effects between cascaded stages, inductors become bulky and lossy at low frequencies. 
> - **Active Filters**: Combine R and C networks with active devices (usually op-amps, using topologies like **Sallen-Key** or **Multiple-Feedback/MFB**). No need for inductors, easy cascading, can provide gain. 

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
