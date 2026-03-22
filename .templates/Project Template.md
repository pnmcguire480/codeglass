---
project: "{{project}}"
stack: React, TypeScript, Tailwind, Supabase, Vite
status: active
last-eval: 
---

# {{project}}

## Overview
<!-- One paragraph: what is this project and what does it do -->


## Stack Notes
<!-- Any project-specific tech choices or quirks -->


## Walkthroughs
```dataview
TABLE task, eval-score, date, patterns
FROM "walkthroughs"
WHERE project = "{{project}}"
SORT date DESC
```

## Rules From This Project
```dataview
TABLE confidence, date
FROM "rules"
WHERE source-project = "{{project}}"
SORT date DESC
```

## Patterns Used
```dataview
LIST
FROM "walkthroughs"
WHERE project = "{{project}}"
FLATTEN patterns AS pattern
GROUP BY pattern
```

## Project-Specific Rules
<!-- Rules that only apply to this project, not globally -->


## Architecture Notes
<!-- How the major pieces connect. Update as you learn more. -->

