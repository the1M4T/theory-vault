---
type: moc
created: <% tp.date.now("YYYY-MM-DD") %>
---


## Big Picture
What is the one fundamental question this domain answers?

## Core Pillars & Intuitions
*

## Concept Index
```dataview
TABLE type AS "Type", status AS "Status"
FROM "20_Atoms"
WHERE contains(domain, this.file.link)
SORT type ASC, file.name ASC
```
