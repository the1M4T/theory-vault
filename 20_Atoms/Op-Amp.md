---
type: model
status: draft
domain:
  - "[[MOC - Circuit Analysis]]"
  - "[[MOC - Analog Electronics]]"
created: 2026-12-28
---


> [!abstract] Feynman Intuition (ELIF)
> 1–3 sentences without jargon. What does this concept actually do? What is the simplest physical, geometric, or computational analogy?

**Resources**
<!-- - [Title](https://...) -->

---

## 1. Formal Statement

> [!info] Op-Amp Equation
> 
> $$
> V_{out}=A_{OL}(V_{+}-V_{-})
> $$

- ${}A_{OL}{}$ – **Open-loop voltage gain**: how many times the op-amp amplifies the input difference when there is no feedback loop; ${}\infty{}$ for an ideal op-amp
- ${}V_{+}{}$ – **Non-inverting input voltage**: voltage at the ${}(+){}$ pin
- ${}V_{-}{}$ – **Inverting input voltage**: voltage at the ${}(-){}$ pin
- ${}(V_{+}-V_{-}){}$ – **Differential input voltage**: often written as ${}V_{d}{}$ or ${}V_{id}{}$

> [!info] Open-loop Comparator
> 
> $$
> V_{out}=V_{sat} \cdot sgn(V_{+}-V_{-})
> $$

- ${}V_{sat}{}$ – **Saturation voltage**: the maximum positive or negative voltage the output can physically reach, set by the power supply rails – for an ideal op-amp, it equals the supply voltage itself
-  ${}sgn{}$ – **Sign function**, which outputs:
	- ${}+1{}$ if ${}V_{+}-V_{-}>0{}$ (so ${}V_{out}=+V_{sat}{}$)
	- ${}-1{}$ if ${}V_{+}-V_{-}<0{}$ (so ${}V_{out}=-V_{sat}{}$)
	-  ${}0{}$ if ${}V_{+}-V_{-}=0{}$ (an unstable theoretical boundary)
---

## 2. Graph Dependencies
* **Prerequisites:** [[Kirchoff's Voltage Law (KVL)]], [[Kirchoff's Current Law (KCL)]], [[Voltage Divider]]
* **Consequences:**
* **Generalizes / Special case of:**

---

## 3. Traps & Edge Cases

> [!warning] Watch the assumptions!
> What breaks when a key assumption is dropped? Give the simplest counterexample.

---

## 4. Active Recall
#flashcards/circuits
<!-- Add cards using: Question :: Answer -->
