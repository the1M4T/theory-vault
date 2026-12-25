---
type: theorem
status: complete
domain:
  - "[[MOC - Circuit Analysis]]"
created: 2026-12-25
---


> [!abstract] Feynman Intuition (ELIF)
> **The output is the sum of the responses to individual inputs.**
> So in electrical circuits, we pick one source, turn off the rest, measure its contribution, add it to the sum, pick another source and do the same thing.
> - **Voltage Source** ${}\to{}$ **Wire**
> - **Current Source** ${}\to{}$ **Break**


---

## 1. Formal Statement

In any linear circuit containing multiple independent sources, the total voltage across or current through any element is the **algebraic sum** of those sources acting alone.

> [!info] Linear Combination of Sources
> 
> $$
> y = \sum_{k=1}^{N} \alpha_{k}V_{k} + \sum_{m=1}^{P} \beta_{m}I_{m}
> $$

**Core Mechanism:** 
- ${}y{}$ is the single voltage or current we want to find
- ${}V_{k}{}$ and ${}I_{m}{}$ are the independent voltage and current sources in the circuit
- ${}\alpha_{k}{}$ and ${}\beta_{m}{}$ are the scaling factors (weights) determined purely by the passive circuit and any linear dependent sources

---

## 2. Graph Dependencies
* **Prerequisites:** [[LTI Systems]] [[Ohm's Law]] [[Kirchoff's Voltage Law (KVL)]] [[Kirchoff's Current Law (KCL)]]
* **Consequences:**
* **Generalizes / Special case of:**

---

## 3. Traps & Edge Cases

> [!warning] Works **only** when:
> - The circuit is linear
> - Solved quantity is linear - i.e. doesn't work for power
> - Independent sources are turned off - dependent stay on

---

## 4. Active Recall
#flashcards/circuits
When applying superposition, how do you deactivate unused **independent** voltage and current sources, and what do you do with **dependent** sources? :: Set independent voltage sources to $0\text{ V}$ (**short circuit / wire**) and independent current sources to $0\text{ A}$ (**open circuit / break**). **Dependent sources must stay active** (do not turn them off).

Can you compute total power dissipated in a resistor by summing the individual powers $P_1 + P_2$ from each active source? Why or why not? :: No — power is **nonlinear (quadratic)** ($P = \frac{V^2}{R} = I^2 R$), so cross-terms appear: $(I_1 + I_2)^2 R = I_1^2 R + I_2^2 R + 2 I_1 I_2 R \neq P_1 + P_2$. Superpose $V$ or $I$ first, then compute $P$ once at the end.

In a linear circuit driven by both a DC source and an AC source of frequency $\omega$, why is superposition especially useful? :: Because each source can be solved in its own natural domain (DC steady state at $s = 0$, AC phasors at $s = j\omega$), and the resulting time-domain voltages/currents are simply added together.
