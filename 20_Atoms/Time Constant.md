---
type: definition
status: in progress
domain:
  - "[[MOC - Circuit Analysis]]"
created: 2026-12-11
---


> [!abstract] Feynman Intuition (ELIF)
> 

---

## 1. Formal Statement 

> [!info] Definition
> 
> $$
> \tau = {R}{C} \tag{1}
> $$
> 
> $$
> \tau = \frac{L}{R} \tag{2}
> $$
> 
> $$
> \text{Unit: seconds [s]} \tag{3} {}
> $$


**Core Mechanism:** Self-regulating negative feedback between stored energy and energy dissipation.

---

## 2. Graph Dependencies 
* **Prerequisites:** [[Ohm's Law]]
* **Consequences:**

---

## 3. Derivation

> [!example] 1 - RC Circuit 
> 1. Apply KCL at the node between R and C:
> $$
> i_{C}(t)+i_{R}(t)=0
> $$
> 2. Substitute the element constitutive relations:
> $$
> L\frac{di_{L}(t)}{dt} + Ri_{L}(t) = 0
> $$
> 3. Separate variables and integrate: 
> $$
> \frac{dv_{C}}{v_{C}} = -\frac{1}{RC}dt \implies \ln|v_{C}(t)| = - \frac{t}{RC}+K
> $$
> 4. Exponentiate both sides (using initial condition ${}v_{C}(0)=V_{0}{}$)
> $$
> v_{C}(t) = V_{0} e^{-\frac{t}{RC}} = V_{0}e^{-\frac{t}{\tau}}
> $$

> [!example] 2 - RL Circuit
> Step-by-step algebraic or physical derivation of the formula.

> [!example] 3 - Dimensional Analysis
> Step-by-step algebraic or physical derivation of the formula.

---

## 4. Proof Sketch
1. Step 1:
2. Step 2:
3. Step 3:

---

## 5. Traps & Edge Cases

> [!warning] Watch the assumptions!
> What breaks when a key assumption is dropped? Give the simplest counterexample.

---

## 6. Active Recall
#flashcards/domain
<!-- Add cards using: Question :: Answer -->
