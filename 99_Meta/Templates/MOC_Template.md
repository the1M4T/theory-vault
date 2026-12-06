---
type: moc
tags:
  - type/moc
created: <% tp.date.now("YYYY-MM-DD") %>
---

# <% tp.file.title %>

## Wielki obrazek (*Big Picture*)
Jakie jest jedno fundamentalne pytanie, na które odpowiada ta dziedzina?

## Główne filary i intuicje
*

## Automatyczny indeks pojęć (*Dataview*)
```dataview
TABLE type AS "Typ", status AS "Status", aliases AS "EN"
FROM "20_Atoms"
WHERE contains(domain, this.file.link)
SORT type ASC, file.name ASC
```
