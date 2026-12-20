---
type: model
status: draft
domain:
  - "[[MOC - Circuit Analysis]]"
created: 2026-12-17
---


> [!abstract] Feynman Intuition (ELIF)
> 1–3 sentences without jargon. What does this concept actually do? What is the simplest physical, geometric, or computational analogy?

---

## 1. Formal Statement

> [!info] R - Resistor
> 
> $$
> U_{R}(s) = R \cdot I_{R}(s)
> $$
> 
> $$
> Z_{R}(s) = R
> $$
 
> [!info] L - Inductor
> 
> $$
> U_{L}(s) = sL \cdot I_{L}(s) - L \cdot i_{L}(0^-)
> $$
> 
> $$
> Z_{L}(s) = sL
> $$

> [!info] C - Capacitor
> 
> $$
> U_{C}(s) = \frac{1}{sC} \cdot I_{C}(s) + \frac{u_{C}(0^-)}{s}
> $$
> 
> $$
> Z_{C}(s)=\frac{1}{SC}
> $$

**Core Mechanism:** What is the key idea that makes this work?

---

## 2. Graph Dependencies
* **Prerequisites:** [[Laplace Transform]] [[Passive Sign Convention (PSC)]] [[Continuity Laws]]
* **Consequences:**
* **Generalizes / Special case of:**

---

## 3. Derivation

> [!example] Derivation
> Step-by-step algebraic or physical derivation of the formula.

---

## 4. Proof Sketch
1. Step 1:
2. Step 2:
3. Step 3:

---

## 5. Traps & Edge Cases

> [!warning] Watch the assumptions!
> - Arrows parallel to passive RLC components point toward the voltage drop, whereas arrows inside voltage source's symbol point toward voltage increase (or drop, if the source's value is negative)

---

## 6. Active Recall
#flashcards/domain
<!-- Add cards using: Question :: Answer -->
