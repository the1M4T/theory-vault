---
type: moc
created: 2026-12-17
---


## Coverage
```dataview
TABLE WITHOUT ID regexreplace(meta(key).path, "^.*MOC - |[.]md$", "") AS "Domain", length(rows) AS "Atoms", length(filter(rows.status, (s) => s = "complete")) AS "Complete"
FROM "20_Atoms"
FLATTEN domain AS d
WHERE contains(d.field, "Mathematics")
GROUP BY d
SORT key ASC
```
