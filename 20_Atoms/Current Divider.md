---
type: theorem
status: in progress
domain:
  - "[[MOC - Circuit Analysis]]"
created: 2026-12-27
---


> [!abstract] Feynman Intuition (ELIF)
> Tells us how much **current** flows through the branches of two paralell resistors.

**Resources**
<!-- - [Title](https://...) -->

---

## 1. Formal Statement

> [!info] Theorem / Definition
> 
> $$
> I_{target}=I \cdot \frac{R_{other}}{R_{target}+R_{other}} = I \cdot \frac{R_{eq}}{R_{target}}
> $$

**Core Mechanism:** We measure how much current is "stopped" by the other resistor, meaning it flows through our target.

---

## 2. Graph Dependencies
* **Prerequisites:** [[Ohm's Law]], [[Kirchoff's Current Law (KCL)]]
* **Consequences:**
* **Generalizes / Special case of:**

---

## 3. Derivation

> [!example] Derivation
> 
> $$
> \frac{1}{R_{eq}} = \frac{1}{R_{target}}+\frac{1}{R_{other}} \tag{1}
> $$
> 
> $$
> \frac{1}{R_{eq}}=\frac{R_{other}+R_{target}}{R_{target} \cdot R_{other}}
> $$
> 
> $$
> R_{eq}=\frac{R_{target}\cdot R_{other}}{R_{target}+R_{other}}
> $$
> 
> $$
> V = I_{total} \cdot R_{eq} \tag{2}
> $$
> 
> $$
> I_{target}=\frac{V}{R_{target}} \tag{3}
> $$



---

## 4. Proof Sketch
1. Step 1: Equivalent Resistance of paralell resistors
2. Step 2: Ohm's Law for Voltage
3. Step 3: Ohm's Law for Target Current 

---

## 5. Traps & Edge Cases

> [!warning] Watch the assumptions!
> What breaks when a key assumption is dropped? Give the simplest counterexample.

---

## 6. Active Recall
#flashcards/circuits
<!-- Add cards using: Question :: Answer -->
