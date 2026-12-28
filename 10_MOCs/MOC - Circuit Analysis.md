---
type: moc
created: 2026-12-10
---


## Big Picture
How does **the current** flow?

## Core Pillars & Intuitions
#### Resistive Networks & Basics
- [[Passive Sign Convention (PSC)]]
- [[Ohm's Law]]
- [[Kirchoff's Voltage Law (KVL)]]
- [[Kirchoff's Current Law (KCL)]]
- [[Electrical Power]]
- [[Voltage Divider]]
- [[Current Divider]]
- [[Superposition Principle]]
- [[Thevenin & Norton Equivalents]]
- [[Tellegen's Theorem]]
#### Time-Domain Transients 
- [[RLC Elements]]
- [[Continuity Laws]]
- [[DC Steady-State Behavior]]
- [[Time Constant]]
- [[First-Order Transient Response]]

#### **S-Domain (Laplace) Analysis**
- [[Laplace Transform]]
- [[S-Domain RLC Models]]
- [[Inverse Laplace & Partial Fractions]]
- [[S-Domain Circuit Analysis]]

#### AC Steady-State (Phasors)
- [[Complex Impedance & Admittance]]
- [[Phasor Analysis]]
- [[Maximum Power Transfer]]

#### Active Circuits & Op-Amps
- [[Op-Amp]]

## Concept Index
```dataview
TABLE type AS "Type", status AS "Status"
FROM "20_Atoms"
WHERE contains(domain, this.file.link)
SORT type ASC, file.name ASC
```

## Resources
```dataview
TABLE WITHOUT ID file.link AS "Atom", L.text AS "Resource"
FROM "20_Atoms"
WHERE contains(domain, this.file.link)
FLATTEN file.lists AS L
WHERE contains(L.text, "](http")
SORT file.name ASC
```
