---
type: moc
created: 2026-12-30
---


## Big Picture
How to send information from one computer to another?

## Core Pillars & Intuitions
#### Architecture & Layering
- [[OSI & TCP-IP]]
#### Access & Legacy Networks
- [[Multiplexing]]
- [[Switching Techniques]]
- [[ISDN]]
#### Data Link Layer
- [[MAC Address]]
#### Transport Layer
- [[TCP]]
- [[UDP]]
#### Traffic Engineering & Quality
- [[GoS, QoS & QoE]]
- [[Traffic Intensity, Erlang & Engset]]
#### Standards & History
- [[Standards Bodies]]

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
