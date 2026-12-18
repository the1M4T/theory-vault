---
type: definition
status: complete
domain:
  - "[[MOC - Signals & Systems]]"
created: 2026-12-17
---


> [!abstract] Feynman Intuition (ELIF)
>It's a system that **scales and adds predictably (Linear)** and **behaves the same way regardless of when you use it (Time-Invariant)**. 

---

## 1. Formal Statement

> [!info] Linearity
> - **Scaling (Homogeneity)**
> $$
> \mathcal{T}\{a\cdot x(t)\}=a\cdot\mathcal{T}\{x(t)\}
> $$
> - **Additivity**
> $$
> \mathcal{T}\{x_{1}(t)+x_{2}(t)\}=\mathcal{T}\{x_{1}(t)\}+\mathcal{T}\{x_{2}(t)\}
> $$

**Core Mechanism:** 
- **Scaling** – if input is multiplied by a constant ${}a{}$, the output gets multiplied as well
- **Additivity** – sum of two signals fed into the system results in the output being sum of their individual outputs

Put together, this is **the principle of superposition**: ${}\mathcal{T}\{ax_{1}(t)+bx_{2}(t)\}=ay_{1}(t)+by_{2}(t){}$. 
It means signals passing through the system do not distort each other or create new frequencies.

> [!info] Time-Invariance
> 
> $$
> \mathcal{T}\{x(t-t_{0})\}=y(t-t_{0})
> $$

**Core Mechanism**: system doesn't change over time.

---

## 2. Graph Dependencies
* **Prerequisites:** [[System Properties]]
* **Consequences:**
* **Generalizes / Special case of:**

---

## 3. Traps & Edge Cases

> [!warning] Watch the assumptions!
> True LTI systems don't exist in the physical world, because extreme conditions and aging eventually break those rules. Still, engineers design systems to stay **as close to LTI as possible**—because that lets us break complex signals into simple pieces and solve them with clean math.
> Engineers have many "tricks" in order to make a system behave as if it was LTI: 
> - **Linearization** – expanding Taylor series around one operating point
> - **Small-signal modeling** – assuming signals are small enough so the curve resembles a straight line
> - **Gain scheduling** – trick used in rocket science: dividing whole process into parts that *can be* linearized
> - **Feedback linearization** – trick used in control theory: feedback loop is used to mathematically cancel out a system's nonlinearity
> - **Quasi-static approximation / Frozen-time assumption** – trick to fix lack of time-invariance: assuming that system's parameters change slowly enough they can be "frozen" in time
> - **Convexification** – a favorite tool in modern control (such as Falcon 9 landings): instead of simplifying a system all the way to a straight line, it's transformed to a convex one, which computers can solve quickly 

---

## 4. Active Recall
#flashcards/signals
Is the system $y(t) = 2x(t) + 3$ linear? Why or why not? :: No — it is **affine**, not linear. A linear system must satisfy the zero-in/zero-out test ($\mathcal{T}\{0\} = 0$ from homogeneity with $a=0$), whereas here $x(t)=0 \implies y(t)=3 \neq 0$ (and $\mathcal{T}\{a x\} \neq a \mathcal{T}\{x\}$).

Are $y(t) = t \cdot x(t)$ and $y(t) = x(2t)$ time-invariant? Why or why not? :: Neither is time-invariant. For $t \cdot x(t)$, shifting the input gives $t \cdot x(t - t_0) \neq (t - t_0)x(t - t_0)$. For $x(2t)$, shifting the input gives $x(2t - t_0) \neq x(2(t - t_0)) = x(2t - 2t_0)$.

What is the principle of superposition, and what does LTI imply about frequencies in the output? :: Superposition combines homogeneity and additivity: $\mathcal{T}\{a x_1(t) + b x_2(t)\} = a y_1(t) + b y_2(t)$. Because signals don't distort each other, an LTI system can only scale and shift existing frequencies — it can **never create new frequencies**.
