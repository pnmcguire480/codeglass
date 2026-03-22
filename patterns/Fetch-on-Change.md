---
name: "Fetch-on-Change"
category: "data"
stack:
aliases:
---

# Fetch-on-Change

## One-Line
Reload data whenever a specific value changes.

## Analogy
Every time the channel changes, tune the radio.

## What It Looks Like
```tsx
useEffect(() => {
  fetchData(hiveId)
}, [hiveId])  // runs again whenever hiveId changes
```

## Where You'll See It
Detail pages where the URL parameter changes. Filtered lists. Anything that responds to a selection.

## Related Patterns
<!-- Add links as you encounter them -->
