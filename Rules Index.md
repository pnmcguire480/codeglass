# Rules Index

Every lesson learned from broken code, successful fixes, and CodeGlass sessions.
Claude reads these before generating code. You add them after understanding why.

---

## All Rules by Stack

### Supabase
```dataview
TABLE confidence, source-project, date
FROM "rules"
WHERE stack = "Supabase"
SORT date DESC
```

### React
```dataview
TABLE confidence, source-project, date
FROM "rules"
WHERE stack = "React"
SORT date DESC
```

### TypeScript
```dataview
TABLE confidence, source-project, date
FROM "rules"
WHERE stack = "TypeScript"
SORT date DESC
```

### Tailwind
```dataview
TABLE confidence, source-project, date
FROM "rules"
WHERE stack = "Tailwind"
SORT date DESC
```

### Vite
```dataview
TABLE confidence, source-project, date
FROM "rules"
WHERE stack = "Vite"
SORT date DESC
```

---

## Rules by Confidence

### High Confidence (proven multiple times)
```dataview
LIST
FROM "rules"
WHERE confidence = "high"
SORT date DESC
```

### Medium Confidence (worked at least once)
```dataview
LIST
FROM "rules"
WHERE confidence = "medium"
SORT date DESC
```

### Emerging (just observed, needs more data)
```dataview
LIST
FROM "rules"
WHERE confidence = "emerging"
SORT date DESC
```

---

## Recently Added
```dataview
TABLE stack, confidence, source-project
FROM "rules"
SORT date DESC
LIMIT 10
```
