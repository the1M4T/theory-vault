---
type: model
status: in progress
domain:
  - "[[MOC - Circuit Analysis]]"
  - "[[MOC - Analog Electronics]]"
created: 2026-12-28
---


> [!abstract] Feynman Intuition (ELIF)
> **Operational Amplifier** is a small electronic circuit (usually an integrated circuit) whose main job is to **amplify the difference in voltage** between its two inputs
> 
> It has two inputs – **inverting ${}(-){}$** and **non-inverting** ${}(+){}$ – and one **output**. It takes the difference between the ${}+{}$ and ${}-{}$ input, multiplies it by a huge number (its **gain**), and pushes the result to the output, up to the limits of its power supply.
> 
> Left on its own, it's a wild horse – it amplifies way too much, so in practice, it's almost always wired with **negative feedback** (a portion of the output is routed back to the ${}-{}$ input). This keeps it in check and lets it do exactly what you tell it to using resistors or capacitors: amplify audio, filter noise, add voltages, or compare two signals.
> 
> **Golden rules of an ideal op-amp:**
> > - ${}I_{+}=I_{-}=0{}$ (no input currents)
> > - ${}V_{+}=V_{-}{}$ (virtual short between the inputs)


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

> [!info] Complete Ideal Op-Amp Model
> 1. **Infinite open-loop gain** (${}A_{OL}=\infty{}$): even an infinitesimally small voltage difference between the inputs is enough to fully drive the output (with negative feedback it forces ${}V_{+}=V_{-}{}$)
> 2. **Infinite input resistance/impedance** (${}R_{in}=\infty{}$): no current flows into or out of the inputs (${}I_{+}=I_{-}=0{}$)
> 3. **Zero output resistance/impedance** (${}R_{out}=0{}$): the output behaves like an ideal voltage source; the output voltage does not depend on the connected load
> 4. **Infinite bandwidth** (${}BW = \infty{}$): it amplifies DC and signals of any arbitrarily high frequency equally well, with no phase shift
> 5. **Infinite slew rate** (${}SR=\infty{}$): the output responds instantenously to step changes at the input
> 6. **Zero input offset voltage** (${}V_{OS}=0{}$): when the voltages at both inputs are equal (${}V_{+}=V_{-}{}$) the output voltage is exactly ${}0V{}$
> 7. **Infinite common-mode rejection ratio** (${}CMRR=\infty{}$): it amplifies only the difference (${}V_{+}-V_{-}{}$) and completely ignores any common-mode signal present at both inputs simultaneously
> 8. **Zero internal noise and temperature drift**: it introduces no thermal or other noise, and its parameters do not depend on temperature or power supply variations (${}PSRR=0{}$)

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
