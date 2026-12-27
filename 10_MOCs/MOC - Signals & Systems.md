---
type: moc
created: 2026-12-17
---


## Big Picture
What is the one fundamental question this domain answers?

## Core Pillars & Intuitions
#### LTI Systems & Time Domain
- [[Unit Step & Dirac Delta]]
- [[System Properties]]
- [[LTI Systems]]
- [[Convolution]]
- [[Eigenfunctions of LTI Systems]]
#### Transform-Domain Analysis
- [[Transfer Function]]
- [[Poles and Zeros]]
#### Frequency Response & Filters
- [[Frequency Response]]
- [[Analog Filters]]
- [[Filter Approximations]]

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
