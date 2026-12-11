---
type: law
status: complete
domain:
  - "[[MOC - Circuit Analysis]]"
created: 2026-12-11
---


> [!abstract] Feynman Intuition (ELIF)
>A charge returning to its starting point in a circuit has the same **electric potential energy** it began with. 

---

## 1. Formal Statement

> [!info] KVL
> 
> $$
> \sum_{i=1}^{n}
> $$

**Core Mechanism:** Conservation of energy. The sum of all voltages around any closed loop in an electrical circuit equals zero. 

---

## 2. Traps & Edge Cases

> [!warning] Watch the assumptions!
> KVL stops working when the electric field along a closed loop can no longer be treated as conservative.
> 1. Time-varying magnetic flux passing through the circuit loop: $\frac{{d\Phi_{B}}}{dt} \neq 0$
> 2. High frequencies and large physical dimensions
> 3. Radiating structures (Antennas)

---

## 3. Active Recall
#flashcards/circuits
What physical principle underlies KVL, and when does KVL break down? :: Conservation of energy (conservative electric field, $\oint \mathbf{E} \cdot d\mathbf{l} = 0$). It breaks down when time-varying magnetic flux threads the loop ($\frac{d\Phi_B}{dt} \neq 0$, Faraday's Law) or when circuit dimensions are comparable to the signal wavelength (high frequency / radiating structures).

Does KVL still hold in circuits with nonlinear elements (diodes, transistors) or capacitors and inductors? :: Yes — KVL depends only on loop topology and the lumped-element (conservative-field) assumption, not on the elements' $i$–$v$ laws.
