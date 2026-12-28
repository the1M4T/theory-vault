---
type: theorem
status: in progress
domain:
  - "[[MOC - Circuit Analysis]]"
created: 2026-12-27
---


> [!abstract] Feynman Intuition (ELIF)
> To have a maximum power output, we need a source with equal resistance as the powered device (**DC -> Resistance Matching**) and flipped sign of the imaginary part – reactance (**AC -> Conjugate Matching**)

**Resources**
<!-- - [Title](https://...) -->

---

## 1. Formal Statement

> [!info] DC
> Condition:
> $$
> R_{L}=R_{S}
> $$
> Maximum Power:
> $$
> P_{max}=\frac{V^{2}_{S}}{4R_{S}}
> $$

- ${}R_{L}{}$ – **Load Resistance**: The resistance of the device drawing power from the circuit
- ${}R_{S}{}$ – **Source Resistance**: The equivalent internal resistance of the power supply (often written as ${}R_{th}{}$)
- **Core mechanism**: High ${}R_{L}{}$ starves current, low ${}R_{L}{}$ drops voltage across the source, and matching them maximizes their product

> [!info] AC
> Condition:
> $$
> Z_{L}=Z^{*}_{th}=R_{th}-jX_{th}
> $$
> Maximum Power in terms of RMS voltage:
> $$
> P_{max}=\frac{|V_{th, rms}|^2}{4R_{th}}
> $$
> Maximum Power in terms of peak voltage (amplitude):
> $$
> P_{max}=\frac{V^2_{m}}{8R_{th}}
> $$

- ${}|V_{th,rms}|{}$ or ${}E_{sk}{}$ – root mean square (RMS) value of the Thevenin open-circuit voltage
- ${}V_{m}{}$ – peak value (amplitude) of the Thevenin source voltage
- **Core mechanism**: ${}V_{rms}=\frac{V_{m}}{\sqrt{ 2 }}{}$
---

## 2. Graph Dependencies
* **Prerequisites:** [[Electrical Power]], [[Thevenin & Norton Equivalents]], [[Complex Impedance & Admittance]], [[Phasor Analysis]]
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
> - Half of the total power is dissipated inside the source itself as heat (efficiency ${}\eta=50\%{}$)

---

## 6. Active Recall
#flashcards/circuits
<!-- Add cards using: Question :: Answer -->
