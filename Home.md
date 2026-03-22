# CodeGlass — Home

Welcome to your code comprehension vault. Everything Claude builds, everything you learn, lives here.

---

## Quick Actions

- [[New Walkthrough]] — Template for logging a CodeGlass session
- [[New Rule]] — Template for adding a learned rule
- [[Pattern Library]] — All named patterns in your stack
- [[Rules Index]] — All accumulated rules

---

## Learning Dashboard

### Recent Walkthroughs
```dataview
TABLE project, eval-score, date, patterns
FROM "walkthroughs"
SORT date DESC
LIMIT 10
```

### Rules by Stack Area
```dataview
TABLE length(rows) AS "Count"
FROM "rules"
WHERE stack
GROUP BY stack
```

### Patterns Most Used
```dataview
TABLE length(rows.file.name) AS "Times Used"
FROM "walkthroughs"
FLATTEN patterns AS pattern
GROUP BY pattern
SORT length(rows.file.name) DESC
LIMIT 10
```

### Project Health
```dataview
TABLE eval-score AS "Last Eval", date AS "Last Updated"
FROM "walkthroughs"
SORT date DESC
GROUP BY project
LIMIT 20
```

---

## The Loop

```
Ask Claude to code something
        ↓
Claude reads rules/ folder first
        ↓
Claude generates code + runs eval
        ↓
Claude writes CodeGlass walkthrough → saved here
        ↓
You read the walkthrough, ask questions
        ↓
New rules extracted → saved here
        ↓
Next run starts smarter
```

---

## Vault Structure

- **patterns/** — Named code patterns with analogies and examples. Wiki-linked from walkthroughs.
- **walkthroughs/** — Every CodeGlass output, one note per task. Organized by project subfolder.
- **rules/** — One note per rule. The compounding memory.
- **projects/** — One index note per project linking to its walkthroughs and rules.
- **journal/** — Daily notes. What you learned, what clicked, what's still fuzzy.
- **scripts/** — Claude Code automation scripts.
- **notebooklm-exports/** — Bundled exports for uploading to NotebookLM.
