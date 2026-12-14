---
type: definition
status: complete
domain:
  - "[[MOC - Circuit Analysis]]"
created: 2026-12-14
---


> [!abstract] Feynman Intuition (ELIF)
> A convention used across passive R, L, C elements to make voltages positive.

---
## 1. Formal Statement

> [!info] Theorem / Definition
> General rule:
> $$
> V = V_{IN} - V_{OUT} \tag{1}
> $$
> $$
> v_{R} = +R \cdot i \tag{2}
> $$
> 
> $$
> v_{L} = +L\frac{di}{dt} \tag{3}
> $$
> 
> $$
> i_{C} = +C\frac{dv}{dt} \tag{4}
> $$

**Core Mechanism:** First it's essential to choose current's direction, best according to the sources' direction and steady state. 
**${}V_{in}{}$ is a positive terminal ${}(+){}$, and ${}V_{out}{}$ is a negative terminal ${}(-){}$**

---

## 2. Traps & Edge Cases

> [!warning] Watch the assumptions!
> - Watch out for pre-assigned directions - they do not change when current changes its direction. When a coil is discharged, but it had ${}i_{L}{}$ pointing opposite, then voltage could be negative in steady state ${}t_{(ooo)}{}$
> - A simple arrow in a circuit doesn't behave like PSC. It's just ${}V_{head}-V_{tail}{}$



---

## 3. Active Recall
#flashcards/circuits
How are reference current and voltage polarity oriented under PSC, and what happens to $v_R$, $v_L$, $i_C$ if you reverse the reference current arrow? :: Reference current $i$ enters the $+$ terminal and leaves the $-$ terminal, giving $+R i$, $+L \frac{di}{dt}$, and $+C \frac{dv}{dt}$. If $i$ instead enters the $-$ terminal, every constitutive law picks up a minus sign ($-R i$, $-L \frac{di}{dt}$, $-C \frac{dv}{dt}$).

Under PSC, what do $p = v \cdot i > 0$ and $p = v \cdot i < 0$ mean, and does a resistor's power ever turn negative if actual current reverses? :: $p > 0$ means the element **absorbs** power; $p < 0$ means it **delivers** power. A passive resistor never has $p < 0$ — if actual current reverses ($i < 0$), $v = Ri$ also flips negative, so $p = vi = i^2 R \ge 0$.
