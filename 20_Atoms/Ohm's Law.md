---
type: law
status: complete
domain:
  - "[[MOC - Circuit Analysis]]"
created: 2026-12-10
---


> [!abstract] Feynman Intuition (ELIF)
> Given a **fixed** pipe constriction (Resistance), higher water pressure (Voltage) results in more water flow (Current)

---

## 1. Formal Statement

> [!info] Resistance form of Ohm's law
> 
> $$
> V = I \cdot R
> $$
> Power:
> $$
> P = I^2R=\frac{V^2}{R}
> $$

**Core Mechanism:** Current is directly proportional to the voltage, given constant resistance

> [!info] Conductance form of Ohm's law
> 
> $$
> I = G \cdot V
> $$
> Power:
> $$
> P = V^2G=\frac{I^2}{G}
> $$

---
## 2. Graph Dependencies
* **Prerequisites:** [[Passive Sign Convention (PSC)]]

---

## 3. Traps & Edge Cases

> [!warning] Watch the assumptions!
>1. It's true just for linear conductors.
> ${}R = \frac{V}{I}{}$ still holds true, but resistance can change due to temperature change (Joule effect), very high frequencies, nano-scale, superconductivity, etc.
> 2. Passive Sign Convention: if the current leaves through the ${}+{}$ terminal, Voltage is negative. 

---

## 4. Active Recall
#flashcards/circuits
If you can compute $R = V/I$ at an operating point of a device (like a diode or heated filament), does that mean it obeys Ohm's Law? :: No — Ohm's Law requires $R$ to be constant (independent of $V$ and $I$, giving a linear $I$–$V$ curve through the origin); $R = V/I$ is just the static resistance at that single point.

Under what sign convention does $V = +IR$ hold, and when does it become $V = -IR$? :: Under the **passive sign convention**, $V = +IR$ when current $I$ enters the $+$ voltage terminal; if $I$ enters the $-$ terminal (leaves $+$), then $V = -IR$.
