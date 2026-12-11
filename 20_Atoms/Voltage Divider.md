---
type: theorem
status: draft
domain:
  - "[[MOC - Circuit Analysis]]"
created: 2026-12-10
---


> [!abstract] Feynman Intuition (ELIF)
> It tells us how much voltage drops across two given resistors in series. 


---

## 1. Formal Statement

> [!info] Theorem / Definition
> 
> $$
> V_{out} = V_{in} \cdot \frac{R_{2}}{R_{1}+R_{2}}
> $$

**Core Mechanism:** It's the original voltage multiplicated by ratio of our primary resistance to the sum of both. 

---

## 2. Graph Dependencies
* **Prerequisites:** [[Ohm's Law]]
* **Consequences:**
* **Generalizes / Special case of:**

---

## 3. Derivation

> [!example] Derivation
> 
> $$
> I = \frac{V_{in}}{R_{1}+R_{2}} \tag{1}
> $$
> 
> $$
> V_{out} = I \cdot R_{2} \tag{2}
> $$
> 
> 
> $$
> V_{out} = \frac{V_{in} \cdot R_{2}}{R_{1}+R_{2}} = V_{in} \cdot \frac{R_{2}}{R_{1}+R_{2}} \tag{3}
> $$

---

## 4. Proof Sketch
1. Step 1: Ohm's Law for current
2. Step 2: Ohm's Law for the voltage of interest
3. Step 3: Substitute the expression for the current

---

## 5. Traps & Edge Cases

> [!warning] Watch the assumptions!
> It works only for resistors in series, not parallel. But it works for multiple in-series resistors, not just two. 

---

## 6. Active Recall
#flashcards
Exam question about the core idea or edge case :: Concise answer for Spaced Repetition.
