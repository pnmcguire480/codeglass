---
name: "List Render"
category: "component"
stack:
aliases:
---

# List Render

## One-Line
Turn an array of data into an array of components using .map(). The key prop is required so React can track which item is which.

## Analogy
Each row in your spreadsheet becomes a card on screen.

## What It Looks Like
```tsx
{hives.map(hive => (
  <HiveCard key={hive.id} hive={hive} />
))}
// key MUST be a unique ID — never use the array index
```

## Where You'll See It
Any list, table, grid, or collection of items. Inspection lists, hive lists, calendar days, nav items.

## Related Patterns
<!-- Add links as you encounter them -->
