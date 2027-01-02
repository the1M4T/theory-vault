---
type: moc
created: 2027-01-02
---


## Big Picture
What is the one fundamental question this domain answers?

## Core Pillars & Intuitions
#### System Architecture
- [[Digital Transmission Chain]]
#### Physical Layer & Link Sharing
- [[Multiplexing]]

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
